# Authorised Penetration Testing and Security Assurance
Client Edition v1.0 | Reusable working template

## Purpose
Assess whether security controls protect an application and its data. This guide covers defensive review, test planning and remediation verification, not exploitation instructions.

## Rules of engagement
Record written authorisation, asset owner, exact in-scope systems, test window, permitted methods, prohibited actions, data handling, emergency contact and stop conditions. Use synthetic accounts and data. Exclude third-party systems unless separately authorised. Stop on unexpected sensitive data or service impact.

## Security review matrix
| Area | Control to verify |
|---|---|
| Authentication | Session expiry, MFA where required, secure recovery |
| Authorisation | Server-side role and object access enforcement |
| Input handling | Schema validation and safe database interfaces |
| Secrets | No credentials in source, logs or client bundles |
| Dependencies | Inventory, advisory review and supported versions |
| Data protection | Encryption, retention and tenant separation |
| Configuration | Secure defaults and minimal exposed services |
| AI prompt injection | Untrusted content cannot grant authority |
| AI tools | Least privilege and independent action validation |
| Retrieval | Permission-aware access and source provenance |
| Audit | Redacted, attributable records and alerting |

## Workflow
Review architecture and threat model; inspect source and configuration; evaluate existing defensive tests in an isolated authorised environment; record observed control gaps; prioritise remediation by impact and likelihood; verify fixes using regression tests. Engage a qualified tester for intrusive assessment under separate rules of engagement.

## Finding template
ID; affected component; revision; control expectation; observed evidence; impact; likelihood; severity rationale; remediation; owner; retest result; residual risk.

## Acceptance
Report coverage and limitations. No findings does not establish security. Unresolved critical risks require an explicit release decision by the responsible owner. Do not expose credentials or private records in reports.

## Reference frameworks
OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
OWASP GenAI Security Project: https://genai.owasp.org/
NIST SSDF: https://csrc.nist.gov/pubs/sp/800/218/final

## Proportionate security review
Start with existing architecture, documented permissions, dependency inventories and defensive test evidence. Check whether the application's required controls are observable and correctly enforced. Prioritise the risks that affect the actual intended use. A checklist completion or clean tool report is not proof of security. Verify remediation using scoped regression checks. Do not provide or execute exploit procedures against external systems; refer intrusive testing to an authorised qualified practitioner.

## Apply this module
“Review the application defensively using the authorised scope, actual source and existing security evidence. Identify material control gaps and the smallest justified remediation or verification action. Use local synthetic fixtures and configuration review where suitable. Do not expand scope or execute intrusive tests.”
