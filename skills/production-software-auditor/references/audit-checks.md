# Audit Scan Patterns, Grading Rubric & Report Template

Load during Step 2 and Step 4 of `production-software-auditor`.

## 1. Targeted Red-Team Search Patterns

Adapt paths and syntax to the repository's language and shell:

- **Hardcoded Secrets, DB URIs & Over-Scoped Tokens (V3):**
  Search for `password ===`, `secret`, `API_KEY`, `SERVICE_ROLE`, `private_key`, `admin123`, `Bearer `, `localStorage.setItem` (with auth/token/admin keys), frontend DB connection URIs, classic `ghp_`/`gho_` tokens, or provider API keys:
  ```bash
  rg -n "(mongodb(\+srv)?|postgres(ql)?|mysql)://[^\"'\s]+:[^\"'\s]+@" src/ client/ app/
  rg -n "(ghp_[A-Za-z0-9]{36}|gho_[A-Za-z0-9]{36}|sk-ant-[A-Za-z0-9_-]+|AIza[0-9A-Za-z_-]{35})" .
  ```
- **Unauthenticated Mutations, Open Redirects, Auth Caching & Missing Validation (V2, V3):**
  Inspect every `POST`, `PUT`, `PATCH`, `DELETE` route handler or controller (`app/api/**/route.*`, `routes/`, `controllers/`). Verify: (1) server-side auth check, (2) authorization/ownership & sequential workflow precondition checks (not read-only `GET` locks), (3) schema validation with domain bounds (`.positive()`, caps), (4) explicit `Cache-Control: private, no-store, max-age=0` + `Vary: Cookie, Authorization` on authenticated responses, (5) parse-then-verify redirects (`new URL(raw, ORIGIN)` — never `startsWith("/")` before `normalize()`):
  ```bash
  rg -n "startsWith\(['\"]/(/)?['\"]\)|posix\.normalize|redirect\(" src/ app/
  rg -n "getSession|getServerSession|Authorization" src/ app/api/ # verify Cache-Control: private, no-store
  ```
- **Edge, Headers, CI/CD, Agent Execution & Supply Chain (V2, V7):**
  Inspect `next.config.*`, `middleware.*`, `vercel.json`, `nginx.conf`, CORS middleware, `.github/workflows/`, IAM/OIDC policies, `AGENTS.md`/`CLAUDE.md`, and dependency diffs. Flag `hostname: '**'`, `Access-Control-Allow-Origin: *` with credentials, missing security headers, unvalidated `fetch(userUrl)`, unpinned GitHub Actions (not 40-char SHA), direct `${{ github.* }}` or `steps.*.outputs` interpolation in `run:`, `PromptPwnd` / unsplit AI triage workflows, vulnerable `run-gemini-cli` (`<0.1.22`), long-lived publish tokens (`NPM_*TOKEN`, `VSCE_PAT`, `OVSX_PAT`), `npm install github:` (CFOR), non-wheel/unhashed `pip install`, `--auto-exec`/`--dangerously-skip-permissions` flags, unscoped OIDC `sub`, and suspicious `postinstall` hooks or planted/stale `AGENTS.md` refs:
  ```bash
  rg -n "uses:\s+[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+@(?!([0-9a-f]{40})\b)" .github/workflows/
  rg -n "\$\{\{\s*(github\.(head_ref|event\.(pull_request|issue|comment)\.(title|body)|commits)|steps\..*\.outputs\.)" .github/workflows/
  rg -n "(claude-code-action|run-gemini-cli@v0\.(0|1\.(1|20|21))\b|codex-action|pull_request_target|issue_comment)" .github/workflows/
  rg -n "(NPM_.*TOKEN|VSCE_PAT|OVSX_PAT|npm install\s+github:|repo:[^\"]+:\*)" .github/ infra/ terraform/
  rg -n "(--auto-exec|--auto-run|--auto-test|--dangerously-skip-permissions|yolo:\s*true)" .github/ scripts/ package.json
  rg -n "\"(preinstall|install|postinstall)\"" node_modules/*/package.json 2>/dev/null
  rg -n "(npm install|pip install|curl |wget |bash -c)" AGENTS.md CLAUDE.md .cursorrules 2>/dev/null
  ```
- **Silent Errors, Fake `200 OK` Fallbacks, Unvalidated Tool Payloads & Broken Retries (V6):**
  Search for empty catches, raw leaks (`error.message` / `err.stack`), silent fallback returns (`null`, `0`, `false`, `[]`, `{}`), hardcoded mock/fallback payloads or `res.status(200).json` inside `catch`, agent/tool handlers passing raw `res.json()` without schema validation/circuit breaker, deep `?.` contract masking, retry/queue `catch`/`except` blocks without `throw`/`raise`, and dropped retry/backoff wrappers in diffs (verify `Idempotency-Key` on payment retries):
  ```bash
  rg -n -U "except\s+[^:]+:\s*\n\s*(pass|return\s+(None|0|0\.0|False|\[\]|\{\}|\"\"|''))" --glob "*.py"
  rg -n -U "catch\s*\([^)]*\)\s*\{[^}]*(return\s+(null|undefined|0|false|\[\]|\{\})|res\.(status\(200\)\.)?json|mock|fallback|dummy)" --glob "*.{ts,tsx,js}"
  rg -l "res\.json\(\)" src/tools/ src/agents/ 2>/dev/null | xargs rg -L "(safeParse|parse\(|validate\(|model_validate)"
  rg -n -U "(retry|backoff|execute|enqueue)[\s\S]{0,200}catch\s*\([^)]*\)\s*\{(?:(?!throw\b)[^}])*\}" --glob "*.{ts,js}"
  rg -n -U "def\s+.*retry[\s\S]{0,200}except\s+[^:]+:\s*\n(?:(?!\s+raise\b).*\n){1,4}" --glob "*.py"
  # In branch/migration diffs: git diff origin/main...HEAD | rg "^-.*(retry|backoff|tenacity|max_attempts|reconnect)"
  ```
- **Database, Concurrency, Pooling & Serverless Bill-Shock Pitfalls (V5):**
  Inspect `*.sql`, `migrations/`, `prisma/schema.prisma`, ORM models, `firestore.rules`, and serverless functions. Verify RLS enabled + `(SELECT auth.uid())` subquery optimization, check `USING (true)` write policies, indexes on FKs/filters, TOCTOU read-modify-write or `$transaction` without `FOR UPDATE`/`isolationLevel`, missing `40P01`/`40001` deadlock retry, direct port `5432` / per-request `new Pool()`/`new PrismaClient()` or `pool.connect()` without `finally { release() }`, recursive Firestore triggers, unbounded `onSnapshot()` without `.limit()`, `get()` multipliers in `firestore.rules`, and destructive API calls:
  ```bash
  rg -n -U "(\.map|for\s*\(|forEach)\s*[\s\S]{0,160}(findUnique|findFirst|findMany|getDoc\(|prisma\.\w+\.find|\.query\()" src/ app/
  rg -n -U "(findUnique|findFirst)\([\s\S]{0,260}(balance|credits|stock|usedAt|quota)[\s\S]{0,220}\.update\(" src/ app/
  rg -n -U "\$transaction\([\s\S]{0,350}findUnique[\s\S]{0,250}\.update\(" src/ app/
  rg -n "new\s+(Pool|PrismaClient)\s*\(|:5432/" src/ app/ api/ prisma/
  rg -n "onSnapshot\(" -A 3 src/ app/ | rg -v "limit\("
  rg -n -U "(onUpdate|onWrite|onDocumentUpdated|onDocumentWritten)[\s\S]{0,400}\.ref\.(update|set)\(" functions/ src/
  rg -n "get\(/databases/" firestore.rules 2>/dev/null
  rg -n -i "(volumeDelete|deleteDatabase|DROP\s+(TABLE|DATABASE|SCHEMA)|TRUNCATE\s+TABLE)" .
  ```
- **Layer Bleed, Drift, Duplication, Flag Soup & Complexity (V4, V7):**
  Check UI/domain/core modules for infrastructure/ORM imports, raw DB/crypto/JWT client bypasses outside canonical wrappers, late in-function imports hiding circular dependencies, arbitrary `*2`/`Part2` linter-appeasement splits, 3+ boolean flag parameters, global mutable state + `Reset*ForTesting` workarounds, parallel FE/BE domain copies, duplicate blocks, files `> 300` lines, and functions with `CCN > 10` or `> 60` lines:
  ```bash
  rg -n "^\s*(from|import)\s+(sqlalchemy|fastapi|httpx|requests|boto3|prisma|pg)\b" app/domain/ src/domain/
  rg -n "^\s{4,}(from|import)\s+" src/ app/
  rg -n "(createHash\(['\"](md5|sha1)['\"]|jwt\.decode\()" src/ --glob "!src/lib/security/**"
  rg -n "(function|def|const)\s+[a-zA-Z0-9_]+(2|Part2|Helper2|And[A-Z][a-zA-Z]+)\b" src/
  rg -n "\([^)]*boolean[^)]*boolean[^)]*boolean|(ForTesting|Reset.*State)" src/ modules/
  # When available: npx jscpd --min-lines 5 --min-tokens 40 --threshold 3 src/ | pylint --disable=all --enable=duplicate-code src/
  # Complexity & boundaries: lizard -C 10 -L 60 src/ | ruff check --select C901,F821,F401 src/ | pyright --strict src/ | lint-imports | npx depcruise src/
  ```
- **Reward Hacking, Type Escapes, Scratch Files & Test Slop/Tampering (V7, V9):**
  Flag unsafe type-check suppressions, auth `dependency_overrides`, opt-out validation flags, overridden equality hacks, disabled tests, deleted assertions in diffs, shallow existence/snapshot test slop (`toBeDefined()`, `expect(container).toBeTruthy()`, blind `toMatchSnapshot()`), excessive cross-layer mocking, and leftover scratch scripts:
  ```bash
  rg -n "(as\s+unknown\s+as|@ts-ignore|@ts-expect-error|#\s*type:\s*ignore|dependency_overrides|should_validate|def\s+__eq__\s*\()" src/ tests/
  rg -n "\.(skip|only)\(|@pytest\.mark\.(skip|xfail)|assert\s+.*\s+is\s+not\s+None\s*$|assert\s+True\s*$|expect\(true\)\.toBe\(true\)|expect\([^)]+\)\.toBeDefined\(\)|expect\(container\)\.toBeTruthy\(\)|toMatch(Inline)?Snapshot\(\)" tests/ __tests__/ src/
  rg -n "(vi\.mock|jest\.mock|unittest\.mock\.patch)" tests/ src/ --stats
  git ls-files --others --exclude-standard | rg "(reproduce|debug|scratch|temp|test_tmp)\."
  rg -n "sys\.path\.insert\(0," --glob "*.py"
  # Diff check when auditing a branch/PR: git diff origin/main...HEAD -- 'tests/**' '*.test.*' '*.spec.*' | rg "^-.*(assert|expect\(|toEqual|toBe|pytest\.raises)"
  ```
- **Visual Slop & WCAG 2.2 Interactive a11y (V1):**
  Search styling for AI-slop tokens, low-contrast muted gray/tiny text (`10–12px`), stripped focus rings (`outline-none`), keyboard traps (`onKeyDown` `preventDefault`), icon-only `<button>` missing `aria-label`, `WCAG 2.5.3` `aria-label` overriding visible text, and `touchmove` `preventDefault()`:
  ```bash
  rg -n "bg-purple-[456]00|from-purple-|blur-3xl|border-white(?!/)|font-\['Inter'\]|text-\[(10|11|12)px\]|text-(gray|slate|zinc|neutral)-(300|400)\b" src/ app/
  rg -n "outline-none|outline:\s*(none|0)|onKeyDown=.*preventDefault" src/ app/
  rg -n "<button[^>]*>\s*<(svg|[A-Z][A-Za-z]*Icon)" src/ app/
  rg -n "<(a|button)[^>]*aria-label=[^>]*>[^<\s]" src/ app/
  ```
- **WebGL / R3F / React Lifecycle & `"use client"` Leakage (V8 — conditional):**
  Verify `"use client"` files do not import heavy chart/utility barrels (use Composition Slots), intervals/listeners have cleanups (`clearInterval`/`removeEventListener`/`AbortController`), `new THREE.WebGLRenderer` lives in an empty-dep `useEffect` with recursive `.dispose()` (not `scene.clear()` alone) + `cancelAnimationFrame` + `setPixelRatio(Math.min(..., 1.5))`, R3F `useFrame` never calls `setState` and geometries/materials are memoized, and GLB assets are compressed (`<= 8 MB`):
  ```bash
  rg -l '^["'\'']use client["'\'']' src/ app/ 2>/dev/null | xargs rg -n 'from ["'\''](recharts|chart\.js|echarts|d3|lodash|moment|@/components)["'\'']'
  rg -l '(setInterval|addEventListener)\(' src/ --glob '*.{tsx,jsx}' 2>/dev/null | xargs rg -L '(clearInterval|removeEventListener|AbortController)'
  rg -n "typeof window\s*!==?\s*['\"]undefined['\"]|localStorage\.getItem|Math\.random\(\)|\.toLocale(Date|Time)?String\(\s*\)|suppressHydrationWarning" src/ app/
  rg -n -U "useFrame\([\s\S]{0,200}set[A-Z]\w*\(" src/
  rg -n "new THREE\.(BoxGeometry|SphereGeometry|BufferGeometry|MeshStandardMaterial|ShaderMaterial|WebGLRenderer)" src/ app/
  find public/ assets/ -type f \( -name '*.glb' -o -name '*.gltf' \) -size +8M 2>/dev/null
  ```

---

## 2. Objective Severity Grading Gates

Never inflate grades when critical security flaws exist:

- **Critical (🔴 Blocker):** Hardcoded credentials/DB URIs/classic `ghp_` or org-owner secrets in client or repo, unauthenticated write/admin API route, IDOR leaking private data, authenticated API responses cached by CDN (missing `Cache-Control: private, no-store`), central tenant/auth/crypto wrapper bypass, missing RLS on private tables, SQL injection/XSS, TOCTOU double-spend / `$transaction` missing row locks on money/quota paths, serverless connection pool exhaustion / `idle in transaction` leaks, unbounded recursive cloud triggers causing bill shock, unpinned third-party GitHub Actions in deploy/release workflows, `${{ github.* }}`/`steps.*.outputs` command injection or `pull_request_target` untrusted checkout, `PromptPwnd`/unsplit AI triage workflows with secrets/shell tools on public triggers, shared release cache poisoning or long-lived publish tokens (`NPM_*TOKEN`) where OIDC is supported, `--auto-exec`/`--dangerously-skip-permissions` in CI, unscoped cloud OIDC `sub`, confirmed slopsquatting/malicious package, fake `200 OK`/hardcoded mock fallback inside `catch`, `catch`-and-log or silently dropped `retry`/`backoff` killing resilience, missing `Idempotency-Key` on payment retries, reward-hacking/validation sabotage (`dependency_overrides` auth bypass, deleted test assertions, `.skip`/`.only` on critical assertions), broken production build (`exit != 0`).
  - *Gate:* Any Critical issue caps overall grade at **C or lower** (or **B-** max if isolated behind strict DB-level RLS with zero data exposure) and sets readiness to **Blocked / Conditional Pass — Fix Criticals Before Launch**.
- **High / Medium (🟡 Warning):** Missing security headers, validate-before-normalize Open Redirect, read-only business-logic locks missing on `POST`/`PATCH`, missing server input bounds (`.positive()`, caps) or outbound tool-call schema validation/circuit breaker, wildcard `hostname: '**'`, missing rate limiting, empty `catch {}` or silent fallback returns (`null`/`0`/`[]`), deep `?. ?? 0` contract masking, raw `error.message` returned to client, missing failure-path/concurrency tests, over-mocked unit-test theater or shallow existence/snapshot test slop, stale `AGENTS.md`/`CLAUDE.md` refs, leftover scratch scripts (`reproduce_*`/`debug_*`), incomplete multi-file refactor call sites, files `> 300` lines, functions `CCN > 10`, N+1 queries / Firestore `get()` rule multipliers / unbounded `onSnapshot`, duplicate code blocks or parallel FE/BE seam drift, arbitrary `*2` splits or 3+ boolean flag soup, global `Reset*ForTesting` state hacks, layer bleed/circular imports, type-escape casts (`as unknown as`, `@ts-ignore`, `# type: ignore`), WCAG 2.2 gaps (`<24px` touch targets, bare `outline-none`, keyboard traps, missing `role="alert"`/`<label htmlFor>`, `WCAG 2.5.3` label mismatch), Next.js `"use client"` heavy bundle imports, SSR `suppressHydrationWarning` / bare `toLocaleString()`, uncleaned `setInterval`/`addEventListener`, reactive `WebGLRenderer` deps, R3F `setState` in `useFrame`, or raw GLB assets `> 8 MB`.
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
