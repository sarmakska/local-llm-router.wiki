# Privacy Pinning

Pinning means: certain requests must go to a backend that does not leave the machine, regardless of normal routing.

## Per-request pinning

Add the header:

```
X-LLR-Sensitivity: high
```

The classifier marks the request as `sensitivity: high`. Your policy should have a route at the top:

```yaml
routes:
  - match: { sensitivity: high }
    backend: local
    reason: "Privacy pin"
```

## Per-tenant pinning

Add a tenant identifier in the header:

```
X-LLR-Tenant: legal-team
```

Then in your classifier extension (small modification to `src/routing/classifier.ts`):

```ts
const SENSITIVE_TENANTS = new Set(['legal-team', 'finance', 'patient-data'])
const tenant = req.headers.get('x-llr-tenant')
if (tenant && SENSITIVE_TENANTS.has(tenant)) {
  classification.sensitivity = 'high'
}
```

## Content-based pinning

For redacting or pinning based on PII detected in the prompt, add a redactor. Simplest approach: regex the prompt for things like UK postcodes, NHS numbers, IBANs, then upgrade `sensitivity` to `high`:

```ts
const PII_PATTERNS = [
  /\b[A-Z]{1,2}\d{1,2}[A-Z]?\s?\d[A-Z]{2}\b/i,  // UK postcode
  /\b\d{3}\s?\d{3}\s?\d{4}\b/,                   // NHS number style
  /\bGB\d{2}[A-Z]{4}\d{14}\b/,                   // UK IBAN
]

if (PII_PATTERNS.some(p => p.test(promptText))) {
  classification.sensitivity = 'high'
}
```

Don't ship this as a single regex stack to production without proper review. Use a real PII detection library (Microsoft Presidio, AWS Comprehend Medical) for serious workloads.

## Audit trail

Every routing decision is logged with the matched route's `reason` field:

```json
{"backend": "local", "reason": "Privacy pin", "tokens_in": 234, "tokens_out": 156, "latency_ms": 412}
```

For compliance you can replay this log to demonstrate that sensitive requests went to local backends.

## Things this does not do

- Encrypt prompts at rest beyond what your platform provides
- Verify that the local Ollama instance is actually local (the router trusts the endpoint URL)
- Stop a malicious local Ollama from exfiltrating data (you trust the operator)

For genuinely high-stakes data (medical records, court cases), pair this router with a hardened isolated environment, audited Ollama deployment, and full-disk encryption.
