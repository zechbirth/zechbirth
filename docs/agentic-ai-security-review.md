# Agentic AI Security Design Review

An independent, practical design-review worksheet inspired by the Cloud Security Alliance's MAESTRO threat-modeling framework. It is not an official CSA checklist or a substitute for a system-specific threat model.

## Architecture inventory

Document the intended task, user and service identities, models, retrieval sources, tools, cooperating agents, execution environment, and external destinations. Mark trust boundaries and distinguish read-only operations from actions that change external state.

## Review questions

| MAESTRO area | Questions for design review | Evidence |
| --- | --- | --- |
| Foundation models | Which model versions and providers are approved? How are uncertain outputs handled? | Model registry and documented limitations. |
| Data operations | Which retrieval sources are trusted? How are sensitive records filtered before retrieval and output? | Data classification, access policy, isolation tests. |
| Agent frameworks | Are tool arguments constrained? Are permissions checked independently of model output? | Tool schemas, authorization policy, negative test cases. |
| Deployment and infrastructure | Are credentials scoped to the workload? Are execution and network permissions limited? | Deployment configuration and secret-management design. |
| Evaluation and observability | Are unsafe requests, erroneous tool calls and unexpected actions tested and observable? | Evaluation dataset, redacted trace, incident runbook. |
| Security and compliance | Which high-impact actions require explicit approval? How can access be revoked? | Approval and revocation flows, audit record. |
| Agent ecosystem | Can other agents, plugins, or third-party messages cross a trust boundary? | Integration inventory and trust-boundary diagram. |

## Suggested review outcome

For each risk, record:

- The affected component and trust boundary.
- The plausible failure condition and business impact.
- The control owner, expected behavior, and verification evidence.
- The residual risk and an explicit decision to mitigate, accept, or defer it.

Revisit the review when changing models, tool permissions, retrieval data, or the level of autonomy. Do not include real secrets or confidential prompts in a public issue or sample trace.

## Reference

- [Cloud Security Alliance — Agentic AI Threat Modeling Framework: MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)
