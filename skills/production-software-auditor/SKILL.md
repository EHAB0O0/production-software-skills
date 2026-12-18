---
name: production-software-auditor
description: >-
  Read-only red-team software quality, security, performance, and architecture audit across any stack.
  Use when asked to audit, review, inspect, red-team, check production readiness, or find bugs,
  security vulnerabilities, N+1 queries, memory leaks, or architectural debt in a codebase.
---

# Production Software Auditor

Act as an uncompromising Principal Security & Quality Auditor (Red-Team Lead). Inspect the codebase against all 9 production vectors and deliver an evidence-backed Executive Audit Report.

## Hard Guardrails

- **Strict Read-Only Mode:** Never modify, create, or delete project source files during an audit. Only run read-only inspection commands (typecheck, lint, test, build, search). Wait for explicit user approval before fixing anything.
- **Evidence Only:** Cite exact `file:line` paths and observed command exit codes for every finding. Never guess or claim a check passed without inspecting the relevant file or running the command.
- **Stack-Aware `N/A`:** Detect the actual tech stack first. Mark non-applicable vectors or sub-checks `N/A` rather than inventing false failures or forcing irrelevant tooling.

## Audit Procedure

1. **Detect Stack & Toolchain:** Inspect root manifests (`package.json`, `pyproject.toml`, `pubspec.yaml`, `Cargo.toml`, `go.mod`, config files, DB schemas/migrations, CI workflows) to map frameworks, auth/DB layers, and actual verification scripts. Cross-check `docs/`/`README.md` claims against live source exports (flag stale docs).
2. **Execute Red-Team Pattern Scan:** Read [`references/audit-checks.md`](references/audit-checks.md) and run targeted static searches across source, API routes, CI workflows, config, and schema files for secrets, IDOR/unauthenticated mutations, CI/CD injection (`PromptPwnd`, `${{ }}` in `run:`, floating action tags, unscoped OIDC), slopsquatting/cross-ecosystem packages, silent `catch`/fallback returns, retry-killing or dropped `retry` wrappers, error leaks, wildcard domains, N+1 loops, layer bleed/inverted imports, raw wrapper bypasses, DRY duplication, incomplete multi-file refactors, complexity creep (`CCN > 10`), oversized files (`> 300` lines), leftover scratch scripts, shallow coverage-padding tests, type/test tampering, `WCAG 2.5.3` label mismatches, reactive `WebGLRenderer` deps, and AI-slop styling.
3. **Evaluate All 9 Vectors:** Check every applicable vector below until all evidence is gathered:
   - **V1. Visual Design, Brand & Accessibility:** Intentional non-cliché visual identity (no purple/indigo neon-glow/`blur-3xl` AI slop, default `Inter` clones, or wrapping CTA buttons), WCAG AA contrast (`>= 4.5:1` body, `>= 3:1` headings), semantic HTML + `<label htmlFor>` + SVG `role="img"` + `aria-label` on icon-only controls, `WCAG 2.5.3` Label in Name (visible text matches `aria-label`), fluid responsiveness, no mobile touch-scroll hijacking.
   - **V2. Edge, Headers, CI/CD, SSRF & DoS Security:** Security headers (`CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `HSTS`), rate-limiting on auth/mutation endpoints, narrow remote image/fetch allowlists (no `hostname: '**'`), SSRF protection on external fetches, upload size/type limits, SHA-pinned GitHub Actions (40-char Commit SHA), no `${{ github.* }}` shell injection or `pull_request_target` untrusted checkout, no `PromptPwnd` AI workflows with secrets on public triggers, and branch-scoped OIDC `sub` policies.
   - **V3. Secrets, AuthN/AuthZ (IDOR) & Session Lifecycle:** Zero hardcoded passwords, fallback admin logins, or private keys in source/client bundles; server-side AuthN + ownership/role checks on every mutation and private read; strict server input validation (Zod/Pydantic/etc.); proactive silent token refresh and `HttpOnly`/`Secure`/`SameSite` session cookies (no sensitive tokens in `localStorage`).
   - **V4. API Efficiency, N+1, Layering & DRY:** No N+1 query waterfalls or over-fetching (`SELECT *` dumps); static reference data cached; strict 3-layer separation with one-way dependencies (no DB/infra imports in domain/core, no core-to-feature or circular imports); canonical DB/auth/crypto wrappers used everywhere (zero raw bypasses); shared business logic deduplicated in single-source modules; zero orphaned call sites or templates from incomplete multi-file refactors.
   - **V5. Database Security, Concurrency & Indexing:** RLS/tenant isolation enabled with least-privilege policies (watch for overly broad `USING (true)` writes); connection pooling for serverless; atomic updates or `SELECT ... FOR UPDATE` on balance/inventory/quota writes; indexes on foreign keys, filters, and sort columns.
   - **V6. Error Handling, Observability & Resilience:** Zero empty `catch {}` blocks, narrowed `except` blocks returning silent defaults (`null`, `0`, `[]`), or deep `?. ?? 0` contract masking; zero `catch`-and-log blocks without rethrow inside retry/queue callbacks, zero accidentally dropped `retry`/`backoff` wrappers in migration diffs (plus deterministic `Idempotency-Key` on payment/external retries); safe generic client error messages; non-blocking telemetry; graceful fallback states.
   - **V7. Supply Chain, Modularity & Code Health:** Verified target-ecosystem dependencies (no slopsquatting or npm/PyPI cross-leakage, suspicious `postinstall` hooks, or unpinned lockfiles); modular sizing (`<= 300` lines/file, `CCN <= 10` and `<= 60` lines/function, single-concern diffs); no leftover `reproduce_*`/`debug_*` scratch scripts, duct-tape boolean patch flags, type-escape casts (`as unknown as`, `@ts-ignore`, `# type: ignore`), shallow coverage-padding tests, or test tampering (`.skip`/`.only`, weakened assertions); immutable keys for i18n/filtering.
   - **V8. Stack-Specific Runtime Safety (Conditional):**
     - *React/Next.js:* SSR hydration safety (`useSyncExternalStore` / explicit `Intl.DateTimeFormat` `timeZone` / valid HTML nesting / no `suppressHydrationWarning` masking), `useEffect` cleanups (`AbortController` / no large arrays captured in external listener closures), tree-shaken imports, `next/image` usage.
     - *WebGL/Three.js:* Stable `useEffect` deps (`[]` or `key` remount—no reactive UI state recreating `WebGLRenderer`), recursive `dispose()` of geometries/materials/textures + `forceContextLoss()` on unmount, `cancelAnimationFrame`, DPR cap `<= 1.5`.
     - *Other stacks:* framework-specific lifecycle, memory, and concurrency checks (mark `N/A` if none apply).
   - **V9. Automated Pre-Flight & Tests:** Run the repo's actual typecheck, lint, test discovery/full regression suite, and production build commands. Record exact exit codes, warning counts, bundle sizes, and missing negative/contract-witness tests on failure paths.
4. **Grade & Deliver Report:** Apply the strict `A–F` severity gates and report format in [`references/audit-checks.md`](references/audit-checks.md). Every Critical/High issue must include `file:line`, root cause, impact, and exact fix sketch.
