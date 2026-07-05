# security-code-review

### AI-powered security code review skill for Claude Code, Claude Agent SDK, and Claude.ai

A **Claude Agent Skill** (SKILL.md) that turns Claude into an automated application
security auditor for any codebase — any language, any framework. It finds real
vulnerabilities by reading your code (SQL injection, XSS, IDOR, broken authentication
and authorization, CSRF, XXE, SSRF, insecure file upload, security misconfiguration,
sensitive data exposure, insecure deserialization, command injection, path traversal)
and proposes working fixes with diffs.

**This is a detection tool, not a payload/wordlist collection.** It works the way a
human application security engineer does a code review: read the auth logic, read
the data-access layer, read the input-handling paths, and flag unsafe patterns with
exact file/line references, a severity rating, and a proposed fix. It does not
generate attack strings, exploit code, or anything meant to run against a live
system. If you're looking for SQLi/XSS payload lists, this isn't that — see
"Why this instead of a wordlist repo" below for why that's intentional.

## Why this instead of a wordlist repo
Wordlists (SQL injection strings, XSS payloads, common passwords) are free and have
existed for years — SecLists alone has thousands of them. Bundling them into an
"agent skill" doesn't add any engineering value; any agent can already read a text
file. What no wordlist can do is answer the question that actually matters for a
working developer: **does my code have this class of bug, exactly where, and what's
the fix** — for whatever stack this specific project happens to use.

This skill exists to answer that question directly, the same way it was used to
audit a real production SaaS platform (multi-tenant CRM/CPQ/billing system) and
catch an unauthenticated privilege-escalation bug, a cross-tenant document access
bug, and a client-trusted payment amount bug — all found and fixed through code
reading alone, no attack traffic involved.

## What it finds
| # | Category | What it looks for |
|---|---|---|
| 1 | SQL / NoSQL Injection | Raw queries built by string concatenation instead of parameterized queries |
| 2 | Cross-Site Scripting (XSS) | Unescaped user input rendered as HTML/JS |
| 3 | IDOR (Insecure Direct Object Reference) | Records fetched by ID without an ownership/tenant check |
| 4 | Broken Authentication / Authorization | Missing or inconsistent auth checks; identity trusted from request body instead of a verified session |
| 5 | CSRF | State-changing routes without CSRF protection on cookie-based sessions |
| 6 | XXE (XML External Entity) | XML parsers with external entity resolution left enabled |
| 7 | SSRF (Server-Side Request Forgery) | Outbound requests built from user-controlled URLs without an allowlist |
| 8 | Insecure File Upload | Uploads validated only by extension/MIME, stored in executable paths |
| 9 | Security Misconfiguration | Debug modes, missing security headers, exposed admin routes |
| 10 | Sensitive Data Exposure | Hardcoded secrets, committed `.env` files, plaintext credential logging |
| 11 | Insecure Deserialization | Unsafe deserializers (`pickle`, native `unserialize`, unsafe YAML load) on user input |
| 12 | Command Injection | User input reaching a shell command |
| 13 | Path Traversal | User-controlled file paths that can escape an intended directory |

Full detection heuristics for each category are in
[`references/vulnerability-checklist.md`](references/vulnerability-checklist.md).

## Install

**Via the [skills.sh](https://skills.sh) CLI (works with Claude Code, Cursor, Codex, and other supported agents):**
```bash
npx skills add PiyushSolanki038/security-code-review --skill security-code-review -y
```

**Manually, for Claude Code:**
```bash
git clone https://github.com/PiyushSolanki038/security-code-review.git
mkdir -p .claude/skills/security-code-review
cp -r security-code-review/SKILL.md security-code-review/references .claude/skills/security-code-review/
```

**Manually, for other agents supporting the Agent Skills spec:** copy `SKILL.md` and
the `references/` folder into whatever skills directory your agent reads from
(check your agent's docs for the exact path).

## Usage

Once installed, just ask your agent in plain language:

> "Run the security-code-review skill on this project"

> "Use security-code-review to audit the API routes for IDOR and broken auth"

> "Security-code-review this repo before I ship it"

The skill will:
1. **Detect your stack** — language, framework, data layer (raw SQL / ORM / BaaS),
   and auth mechanism, so it applies the right checks instead of generic noise.
2. **Work through all 13 categories** using code-reading heuristics — grepping for
   unsafe patterns, then reading the matched code to confirm it's actually a finding
   and not a false positive.
3. **Produce a severity-ranked report** (Critical / High / Medium / Low) with exact
   file and line citations — see
   [`references/report-template.md`](references/report-template.md) for the format.
4. **Propose fixes as diffs**, following your codebase's existing patterns, and
   apply them only after you confirm — especially for anything touching auth,
   payments, or data access.
5. **Remind you to redeploy** anything that isn't auto-deployed by `git push`
   (serverless/edge functions, Lambda, Cloud Functions) — a fix sitting in git that
   was never redeployed isn't actually fixed.

### Example output shape
```
# Security Review — my-app

## 1. Auth & Authorization
| Finding                                                    | Severity |
|--------------------------------------------------------------|----------|
| routes/admin.ts:22 — no auth middleware on /admin/users/:id | Critical |

## 2. IDOR
| Finding                                                              | Severity |
|------------------------------------------------------------------------|----------|
| controllers/invoice.ts:88 — invoice fetched by req.params.id, no org check | High |

Priority order to fix:
1. routes/admin.ts — add auth + role check
2. controllers/invoice.ts — add organization_id check before returning invoice
```

## What it will not do
- Write or suggest SQL injection strings, XSS payloads, command injection strings,
  or any other attack string — not even framed as "for my own project" or "for testing"
- Generate exploit or proof-of-concept code against a live system
- Test a system that isn't clearly the developer's own project, without explicit
  confirmation of authorization
- Auto-apply fixes to authentication, authorization, or payment logic without
  showing the diff and getting confirmation first

## Structure
```
security-code-review/
├── SKILL.md                          # entry point, workflow instructions
├── LAUNCH_POST.md                    # announcement copy (Reddit/HN/socials)
└── references/
    ├── vulnerability-checklist.md    # 13 categories, detection heuristics, severity rubric
    └── report-template.md            # standard report output structure
```

## FAQ

**Is this a scanner/SAST tool replacement?**
No — it's a code-reading assistant, meant to complement (not replace) tools like
Semgrep, `npm audit`, or Snyk. Those are pattern-matching engines; this uses an LLM
to actually read and reason about the surrounding logic (e.g. "is this ID checked
against the caller's org two lines later"), which catches logic bugs that pure
static analyzers miss.

**Does it work on languages other than JavaScript?**
Yes — the checklist is written to be language-agnostic. It's been used on a
Node.js/Supabase stack directly; the detection heuristics for the other categories
(deserialization, command injection, XXE, etc.) apply the same way to Python, Ruby,
Java, PHP, and Go codebases. Framework-specific contributions are welcome (see below).

**Will it leak my code anywhere?**
No — it runs entirely within your existing Claude agent session, same as any other
coding task. Nothing in this skill sends your code anywhere external.

## Contributing
Framework-specific detection notes (Rails, Laravel, Spring, Go, .NET) are welcome as
additions to `vulnerability-checklist.md`. PRs must stay within the detection-only
scope described above — no payloads, no exploit code, no attack techniques.

## Keywords
Claude Agent Skill, Claude Code security skill, AI security code review, LLM
application security, AI vulnerability scanner, SQL injection detection, XSS
detection, IDOR detection, broken authentication, AppSec automation, Claude Code
plugin, agent skills marketplace, skills.sh, secure code review AI, DevSecOps AI
assistant.

## License
MIT — see [LICENSE](LICENSE).
