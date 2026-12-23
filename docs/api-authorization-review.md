# API Authorization Review Checklist

A practical review worksheet for REST APIs and service integrations. Apply it to applications you own or are explicitly authorized to assess; use synthetic records and test identities.

## 1. Establish the access model

- Document the endpoints, data owners, tenant boundaries, roles, scopes, and administrative operations.
- Describe what each identity should be able to read, create, alter, and delete.
- Separate authentication (who is calling) from authorization (what that caller is allowed to do).
- Identify the component responsible for enforcing each authorization decision.

## 2. Validate boundaries

| Control | Review question | Evidence to capture |
| --- | --- | --- |
| Object-level authorization | Can a principal access only the objects it is entitled to use? | Allow and deny cases for two synthetic identities and two objects. |
| Function-level authorization | Are privileged actions restricted according to the agreed role model? | Role matrix and results for permitted and denied actions. |
| Property-level authorization | Are readable and writable fields limited to the principal's permissions? | Expected and actual response/update fields for each role. |
| Tenant isolation | Is the tenant context resolved from trusted identity and checked against the resource? | Cross-tenant denial using synthetic data. |
| Service identity | Are machine credentials limited to their required audience, scopes, and resources? | Token configuration and approved operations (without recording secrets). |
| Auditability | Are authorization denials and sensitive changes traceable without exposing personal data or credentials? | Redacted sample audit records and correlation IDs. |

## 3. Close the review

For each finding, record the expected rule, actual behavior, affected boundary, business impact, proposed remediation, and retest evidence. Avoid recording raw tokens, secrets, or personal data in GitHub issues, logs, or screenshots.

Treat UI restrictions as usability controls, not a substitute for server-side authorization. Test allow and deny cases whenever an access policy changes.

## References

- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x00-header/)
- [API1:2023 — Broken Object Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)
