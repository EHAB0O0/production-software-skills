# Audit Scan Patterns, Grading Rubric & Report Template

Load during Step 2 and Step 4 of `production-software-auditor`.

## 1. Targeted Red-Team Search Patterns

Adapt paths and syntax to the repository's language and shell:

- **Hardcoded Secrets & Fallback Credentials (V3):**
  Search for `password ===`, `secret`, `API_KEY`, `SERVICE_ROLE`, `private_key`, `admin123`, `Bearer `, `localStorage.setItem` (with auth/token/admin keys).
- **Unauthenticated Mutations & Missing Validation (V3):**
  Inspect every `POST`, `PUT`, `PATCH`, `DELETE` route handler or controller (`app/api/**/route.*`, `routes/`, `controllers/`). Verify: (1) server-side auth check, (2) authorization/ownership check, (3) schema validation (`zod`, `pydantic`, `joi`, `valibot`).
- **Edge, Headers, CI/CD & Supply Chain (V2, V7):**
  Inspect `next.config.*`, `middleware.*`, `vercel.json`, `nginx.conf`, CORS middleware, `.github/workflows/`, IAM/OIDC policies, and dependency diffs. Flag `hostname: '**'`, `Access-Control-Allow-Origin: *` with credentials, missing security headers, unvalidated `fetch(userUrl)`, unpinned GitHub Actions (not 40-char SHA), direct `${{ github.* }}` interpolation in `run:`, `PromptPwnd` AI workflows on public triggers, unscoped OIDC `sub`, and suspicious/slopsquatted/cross-ecosystem packages or `postinstall` hooks:
  ```bash
  rg -n "uses:\s+[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@(?!([0-9a-f]{40})\b)" .github/workflows/
  rg -n "\$\{\{\s*github\.(head_ref|event\.(pull_request\.(title|body)|issue\.(title|body)|comment\.body|commits))" .github/workflows/
  rg -n "(claude-code-action|run-gemini-cli|codex-action|pull_request_target|issue_comment)" .github/workflows/
  rg -n "\"(preinstall|install|postinstall)\"" node_modules/*/package.json 2>/dev/null
  ```
- **Silent Errors, Masking & Broken/Dropped Retries (V6):**
  Search for empty catches (`catch (e) {}`, `catch {}`, `except: pass`), raw leaks (`error.message` / `err.stack` in HTTP responses), silent fallback returns (`catch`/`except` returning `null`, `0`, `false`, `[]`, `{}`), deep `?.` contract masking (`(\?\.[A-Za-z0-9_]+){3,}\s*(\?\?|\|\|)\s*(0|''|""|\[\]|\{\}|null|false)`), retry/queue `catch`/`except` blocks that log/return without `throw`/`raise`, and accidentally deleted retry/backoff wrappers in migration diffs (verify `Idempotency-Key` on payment/mutation retries):
  ```bash
  rg -n -U "except\s+[^:]+:\s*\n\s*(pass|return\s+(None|0|0\.0|False|\[\]|\{\}|\"\"|''))" --glob "*.py"
  rg -n -U "catch\s*\([^)]*\)\s*\{[^}]*return\s+(null|undefined|0|false|\[\]|\{\})" --glob "*.{ts,tsx,js}"
  rg -n -U "(retry|backoff|execute|enqueue)[\s\S]{0,200}catch\s*\([^)]*\)\s*\{(?:(?!throw\b)[^}])*\}" --glob "*.{ts,js}"
  rg -n -U "def\s+.*retry[\s\S]{0,200}except\s+[^:]+:\s*\n(?:(?!\s+raise\b).*\n){1,4}" --glob "*.py"
  # In branch/migration diffs: git diff origin/main...HEAD | rg "^-.*(retry|backoff|tenacity|max_attempts|reconnect)"
  ```
- **Database & RLS Pitfalls (V5):**
  Inspect `*.sql`, `migrations/`, `prisma/schema.prisma`, ORM models. Verify RLS enabled on every public table, check `USING (true)` / `WITH CHECK (true)` on write policies, verify indexes on FKs/filters, check read-then-write race conditions.
- **Layer Bleed, Drift, Duplication & Complexity (V4, V7):**
  Check UI/domain/core modules for infrastructure/ORM imports, raw DB/crypto/JWT client bypasses outside canonical wrappers, late in-function imports hiding circular dependencies, N+1 `await` loops, duplicate blocks, files `> 300` lines, and functions with `CCN > 10` or `> 60` lines:
  ```bash
  rg -n "^\s*(from|import)\s+(sqlalchemy|fastapi|httpx|requests|boto3|prisma|pg)\b" app/domain/ src/domain/
  rg -n "^\s{4,}(from|import)\s+" src/ app/
  rg -n "(createHash\(['\"](md5|sha1)['\"]|jwt\.decode\()" src/ --glob "!src/lib/security/**"
  # When available: npx jscpd --min-lines 5 --min-tokens 40 --threshold 3 src/ | pylint --disable=all --enable=duplicate-code src/
  # Complexity & boundaries: lizard -C 10 -L 60 src/ | ruff check --select C901 src/ | lint-imports | npx depcruise src/
  ```
- **Reward Hacking, Type Escapes, Scratch Files & Test Tampering (V7, V9):**
  Flag unsafe type-check suppressions, overridden equality hacks, disabled tests, shallow coverage-padding tests (`assert ... is not None` / `assert True`), leftover scratch scripts, out-of-scope diffs, and unreviewed changes to test/lint configs:
  ```bash
  rg -n "(as\s+unknown\s+as|@ts-ignore|@ts-expect-error|#\s*type:\s*ignore|def\s+__eq__\s*\()" src/ tests/
  rg -n "\.(skip|only)\(|@pytest\.mark\.(skip|xfail)|assert\s+.*\s+is\s+not\s+None\s*$|assert\s+True\s*$" tests/
  git ls-files --others --exclude-standard | rg "(reproduce|debug|scratch|temp|test_tmp)\."
  rg -n "sys\.path\.insert\(0," --glob "*.py"
  # Diff check when auditing a branch/PR: git diff --shortstat origin/main...HEAD | git diff --name-only origin/main...HEAD | rg "(test|spec|__tests__|eslint|ruff|tsconfig|pyproject)"
  ```
- **Visual Slop & a11y (V1):**
  Search styling for AI-slop tokens, icon-only `<button>` missing `aria-label`, `WCAG 2.5.3` `aria-label` overriding visible text, and `touchmove` `preventDefault()`:
  ```bash
  rg -n "bg-purple-[456]00|from-purple-|blur-3xl|border-white(?!/)|font-\['Inter'\]" src/ app/
  rg -n "<button[^>]*>\s*<(svg|[A-Z][A-Za-z]*Icon)" src/ app/
  rg -n "<(a|button)[^>]*aria-label=[^>]*>[^<\s]" src/ app/
  ```
- **WebGL / React Lifecycle (V8 — conditional):**
  Verify `new THREE.WebGLRenderer` lives in an empty-dep `useEffect` (no mutable state like `isDark` recreating contexts) with recursive `.dispose()` (including textures) + `cancelAnimationFrame` + `setPixelRatio(Math.min(..., 1.5))`; check `import * as`, `useEffect` cleanups/`AbortController`, and SSR hydration hazards:
  ```bash
  rg -n "typeof window\s*!==?\s*['\"]undefined['\"]|localStorage\.getItem|Math\.random\(\)|\.toLocale(Date|Time)?String\(\s*\)|suppressHydrationWarning" src/ app/
  rg -n "(addEventListener|setInterval|setTimeout|\.subscribe\(|new THREE\.WebGLRenderer)" src/ app/
  ```

---

## 2. Objective Severity Grading Gates

Never inflate grades when critical security flaws exist:

- **Critical (🔴 Blocker):** Hardcoded credentials/secrets in client or repo, unauthenticated write/admin API route, IDOR leaking private data, central tenant/auth/crypto wrapper bypass, missing RLS on private tables, SQL injection/XSS, unpinned third-party GitHub Actions in deploy/release workflows, `${{ github.* }}` command injection or `pull_request_target` untrusted checkout, `PromptPwnd` AI workflow with secrets/shell tools on public triggers, unscoped cloud OIDC `sub`, confirmed slopsquatting/malicious package, `catch`-and-log or silently dropped `retry`/`backoff` killing resilience, missing `Idempotency-Key` on payment retries, reward-hacking/test tampering (hardcoded test fixtures, `.skip`/`.only` on critical assertions), broken production build (`exit != 0`).
  - *Gate:* Any Critical issue caps overall grade at **C or lower** (or **B-** max if isolated behind strict DB-level RLS with zero data exposure) and sets readiness to **Blocked / Conditional Pass — Fix Criticals Before Launch**.
- **High / Medium (🟡 Warning):** Missing security headers, wildcard `hostname: '**'`, missing server input schema validation, missing rate limiting, empty `catch {}` or silent fallback returns (`null`/`0`/`[]`), deep `?. ?? 0` contract masking, raw `error.message` returned to client, missing failure-path witness tests or shallow coverage-padding tests, leftover scratch scripts (`reproduce_*`/`debug_*`), incomplete multi-file refactor call sites, files `> 300` lines, functions `CCN > 10`, N+1 queries, duplicate code blocks, layer bleed/circular imports, type-escape casts (`as unknown as`, `@ts-ignore`, `# type: ignore`), `WCAG 2.5.3` label mismatch or missing `<label htmlFor>`, SSR `suppressHydrationWarning` / bare `toLocaleString()`, reactive `WebGLRenderer` `useEffect` deps.
  - *Gate:* Multiple High/Medium issues cap grade at **B+**.
- **Grade A / A+:** Zero Critical issues, zero High issues, all applicable automated checks (`typecheck`, `lint`, `tests`, `build`) pass with exit code `0`.

---

## 3. Executive Audit Report Template

```markdown
# 🛡️ Production Quality & Security Audit Report

## 1. Executive Summary & Scorecard
- **Overall Grade:** [A+ / A / B+ / B / C / D / F]
- **Production Readiness:** [Ready for Launch / Conditional Pass / Blocked by Critical Issues]
- **Stack Detected:** [Frameworks, DB, Auth, Tooling]
- **Mode Confirmation:** Read-only audit — zero project files modified.

## 2. Vector Breakdown (9 Vectors)
| Vector | Status | Summary |
| :--- | :---: | :--- |
| 1. Visual Design, Brand & a11y | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 2. Edge, Headers, SSRF & DoS | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 3. Secrets, AuthN/AuthZ & Sessions | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 4. API, N+1, Layers & DRY | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 5. Database, RLS, Locks & Indexes | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 6. Error Handling & Resilience | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 7. Supply Chain & Modularity | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 8. Stack-Specific Runtime Safety | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Concise finding] |
| 9. Automated Pre-Flight & Tests | 🟢 / 🟡 / 🔴 / ⚪ N/A | [Exact commands & exit codes] |

## 3. Critical & High Findings (Evidence-Backed)
- **[Severity] Title** — `path/to/file:L10-L25`
  - **Root Cause:** ...
  - **Impact:** ...
  - **Exact Fix:** ...

## 4. Automated Verification Output
- List exact commands executed, exit codes, error/warning counts, and key metrics.

## 5. Prioritized Remediation Plan
1. [P0 Critical fixes]
2. [P1 High/Medium hardening]
3. [P2 Polish & testing]
```
