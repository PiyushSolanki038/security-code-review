# Security Audit Report Template

Use this structure when reporting findings. Keep tone factual, not alarmist.

```
# Security Review — [project name]

Scope note: [state what was actually reviewed — e.g. "backend/ and supabase/functions/;
note if anything is dead code / not wired into the running app, since unwired code is
still worth flagging as future risk"]

## 1. Auth & Authorization
| Finding | Severity |
|---|---|
| file:line — one-line description of the actual issue | Critical/High/Medium/Low |

## 2. Multi-Tenant / Access Isolation
(same table format — omit section if not applicable, e.g. single-tenant apps)

## 3. Input Validation (SQLi / XSS / Command Injection / Path Traversal)
(same table format)

## 4. Exposed Secrets
(same table format — always explicitly state whether findings are in git history or
just present locally, since that changes urgency)

## 5. Other (SSRF, XXE, Deserialization, Misconfiguration, File Upload, CSRF)
(same table format, group whatever's relevant)

## Priority order to fix
1. [most critical first, in the order they should actually be tackled]
2. ...

No fixes applied yet — confirm which to tackle first. / OR / list what was fixed if
already applied in this pass.
```

## Notes on good reporting
- Cite exact file + line ranges, not vague descriptions like "somewhere in the auth code."
- Distinguish "this is live and reachable today" from "this is currently dead code but
  would be a problem if wired up" — both matter, but they're not equally urgent.
- Call out good patterns too when consistently applied (e.g. "all 100+ call sites use
  the module-scope helper correctly") — this is useful signal, not just padding.
- Don't inflate severity for impact. A dead-code finding is Low even if the same
  pattern would be Critical if live — say both facts.
