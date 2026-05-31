# Privacy Pinning

Pinning means certain requests must go to a backend that does not leave the
machine, regardless of normal routing or latency budgets. A privacy-pinned route
sets no fallback, so it is never shifted to the cloud even when the local model
is slow.

## Per-request pinning

Add the header:

```
X-LLR-Sensitivity: high
```

The classifier marks the request `sensitivity: high`. Your policy should have a
route at the top:

```yaml
routes:
  - match: { sensitivity: high }
    backend: local
    reason: "Privacy pin"
```

Because this route has no fallback and no latency budget, the request always
goes local.

## Per-tenant pinning

Add a tenant identifier in the header:

```
X-LLR-Tenant: legal-team
```

Then in a small extension to `src/routing/classifier.ts`, upgrade sensitivity
for known tenants:

```ts
const SENSITIVE_TENANTS = new Set(['legal-team', 'finance', 'patient-data'])
const tenant = req.headers.get('x-llr-tenant')
if (tenant && SENSITIVE_TENANTS.has(tenant)) {
  classification.sensitivity = 'high'
}
```

## Content-based pinning

To pin based on PII detected in the prompt, add a redactor. The simplest
approach is to regex the prompt for things like UK postcodes, NHS numbers, or
IBANs and upgrade `sensitivity` to `high`:

```ts
const PII_PATTERNS = [
  /\b[A-Z]{1,2}\d{1,2}[A-Z]?\s?\d[A-Z]{2}\b/i,  // UK postcode
  /\b\d{3}\s?\d{3}\s?\d{4}\b/,                   // NHS number style
  /\bGB\d{2}[A-Z]{4}\d{14}\b/,                   // UK IBAN
]

if (PII_PATTERNS.some((p) => p.test(promptText))) {
  classification.sensitivity = 'high'
}
```

Do not ship a single regex stack to production without proper review. Use a real
PII detection library (Microsoft Presidio, AWS Comprehend Medical) for serious
workloads.

## Audit trail

Every backend call is recorded in the metrics database with backend, latency,
success, and any fallback. For compliance you can query it to demonstrate that
sensitive traffic was served by the local backend over a given window.

## Things this does not do

- Encrypt prompts at rest beyond what your platform provides.
- Verify that the local Ollama instance is actually local (the router trusts the
  endpoint URL).
- Stop a malicious local Ollama from exfiltrating data (you trust the operator).

For genuinely high-stakes data (medical records, court cases), pair this router
with a hardened isolated environment, an audited Ollama deployment, and
full-disk encryption.
