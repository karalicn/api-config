# Security review

**Project:** `api-config`, a static repository of signed game API configuration lists.  
**Reviewed:** 2026-12-10.  
**Scope:** All tracked files and all three commits reachable from the fetched repository refs; configuration, history, and available security-relevant surfaces were reviewed.

No high-risk or confirmed exploitable vulnerabilities were identified. The findings below are limited to a signing-key blast-radius concern and contact information in commit metadata.

| ID | Severity | Title | File:line (or commit SHA) | Description | Recommended fix |
|---|---|---|---|---|---|
| SR-01 | Low | Signing key shared across brands | `/home/runner/work/api-config/api-config/README.md:14` | The documented offline RSA signing key is shared by all brands. If compromised, it could allow an attacker to sign configuration for every brand that trusts that key. No private key was found in the repository. | Consider separate signing keys and verifier trust anchors per brand. If the shared trust domain is intentional, document the accepted blast radius and maintain a key-rotation and revocation plan. |
| SR-02 | Info | Author email stored in commit metadata | `ed06a0285ee8710d592fa36f87d7814e4d6535ba`; `74fcefe079a67c14b0ed808d925cd463538d86d6`; `ae2a6aae71a57c41da850228a74020db4c864665` | Author and committer email fields are present in the reviewed commit metadata. They are not application logs or credentials, but would be visible to repository readers if the repository is public. No email value is reproduced here. | Use a GitHub-provided noreply address for future commits if desired. If the repository is to be public and past contact details should not be exposed, assess whether history rewriting is appropriate before publication. |

## Secrets in git history

None found. The current files and all tracked blobs in the three reachable commits were checked for likely passwords, API keys, tokens, private keys, keystores, certificates, connection strings, service-account JSON, and sensitive filenames. The `.sig` files contain public signatures, not private keys. No secret values are included in this report.

## Not reviewed / limitations

- The repository contains static JSON, signatures, documentation, and a minimal HTML index; it has no application authentication or authorization implementation, server-side request handling, mobile application, dependency manifests, CI workflows, Docker/Quadlet/Caddy configuration, or application logging to assess.
- The live hosting configuration and deployed headers (including HTTPS, HSTS, and CORS behavior) were not available in this repository and were not tested.
- The signing public key and verification implementation are not present, so the signatures and client-side validation, rollback protection, and key pinning could not be independently verified. The README references signing/verification scripts outside this repository.
- The history review covers the three commits reachable from the refs fetched for this review. Unreachable or deleted commits not exposed by those refs could not be assessed.
- No dependency manifests were present, so known-CVE dependency analysis was not applicable.
