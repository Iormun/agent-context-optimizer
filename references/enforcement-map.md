# Converting prose to executable checks

| Prose claim | Candidate enforcement | Proof before removing prose |
| --- | --- | --- |
| No circular dependencies | Import graph / architecture test; compiler for Go package cycles | Deliberately introduced cycle fails check |
| Do not suppress lint/type errors | Ruff/ESLint/type-checker suppression policy | New unapproved suppression fails, justified exception passes |
| Never use untyped external payloads | Typed boundary, schema validation, contract tests | Malformed payload rejected and typed path passes |
| Keep API compatibility | Public API snapshot, contract or integration tests | Breaking change fails test |
| Never commit secrets | Secret scanner and CI gate | Synthetic canary detected without exposing secrets |
| Follow layering rules | Dependency boundary test | Forbidden import fails |
| Use approved licenses | Dependency license policy tool | Disallowed dependency detected |
| Preserve business invariants | Domain tests plus concise explanatory documentation | Representative violating scenario fails |

Procedure: identify claim and scope -> identify existing checker -> add/configure rule with narrow exceptions -> add negative and positive tests -> run on clean baseline -> document owner and maintenance -> only then propose prose deletion. Do not claim CI enforcement unless CI actually runs the check. Existing failures should be baselined and ratcheted, not hidden by blanket ignores. Never edit CI or install packages without authorization.
