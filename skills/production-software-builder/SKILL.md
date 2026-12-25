---
name: production-software-builder
description: >-
  Production engineering standard for writing, architecting, or refactoring software across any stack.
  Use when implementing features, designing APIs or database schemas, building UI, or fixing bugs so
  output meets zero-trust security, concurrency, error-handling, modularity, accessibility, and test standards.
---

# Production Software Builder

Build production-ready software on the first pass. Apply every applicable rule below before declaring work complete; load conditional stack references only when the target repository uses that technology.

## Workflow

1. **Inspect Environment First:** Read repo manifests (`package.json`, `pyproject.toml`, `pubspec.yaml`, `Cargo.toml`, schema/config files) and live source exports—never trust stale `docs/`, `README.md`, `AGENTS.md`, or `CLAUDE.md` over actual code. Keep context scoped via targeted search.
2. **Design Before Coding:** Diagnose root causes first, check existing installed libraries and middleware/extension hooks before writing custom algorithms, and define data model, trust boundaries, layer separation, and error paths before editing files.
3. **Implement Cleanly:** Write modular, typed, DRY code following all tracks below. For wide multi-file renames/migrations, use deterministic AST/LSP codemods (`ast-grep`, `jscodeshift`, `libcst`, `ts-morph`, compiler refactoring) and verify zero stale references remain across templates, configs, and tests.
4. **Verify Exhaustively:** Keep edits scoped (`git diff --stat`), remove any temporary `reproduce_*`/`debug_*` scratch scripts, run bounded quiet test/lint output (e.g., `pytest -q --tb=short --maxfail=3`) to avoid context bloat, and reset/re-diagnose after 3 consecutive failed fix attempts instead of thrashing. Run the repo's real typecheck, lint, test discovery/full regression suite, and build commands; all must pass with exit code `0`.

---

## 1. Zero-Trust Security, Secrets & Access Control

- **Secrets, Token Scope & Rotation Hygiene:** Load all keys, tokens, DB URIs, and admin credentials strictly from server-only environment variables or a secret manager—never embed them in source files or client bundles. Scope automation/CI/agent tokens to single-repo/non-prod least privilege (never classic `ghp_`, org-owner, or account-scoped tokens). If a secret leaks in Git, revoke and rotate it immediately; never rely on `git reset`/`push --force`.
- **Server-Side AuthN, AuthZ (Anti-IDOR) & Mutation Preconditions:** Authenticate the caller and verify resource ownership/role and sequential business-logic preconditions on the server in every mutation (`POST`/`PUT`/`PATCH`/`DELETE`) and private read endpoint. Never enforce locks only on `GET` reads or client UI.
- **Inbound, Outbound & Redirect Boundary Validation:** Validate and sanitize every untrusted inbound input (JSON body, query params, headers, uploads) with strict domain bounds (e.g., `.positive()`, `.int()`, max caps) using Zod/Pydantic/Valibot before business logic or DB calls. Also validate outbound tool/API responses with schemas and circuit-break on empty `{}` or missing required fields under `HTTP 200 OK` before downstream writes or LLM context ingestion. For redirects, parse/normalize first (`new URL(raw, APP_ORIGIN)`), then verify `parsed.origin === APP_ORIGIN` and `!parsed.pathname.startsWith("//")` (never validate before `normalize()`).
- **Session, Cache & Token Lifecycle:** Refresh access tokens proactively before expiry (e.g., at 75% lifespan) or delegate to an official Auth SDK. Store session credentials in `HttpOnly`, `Secure`, `SameSite=Strict` (or `Lax` where OAuth requires) cookies rather than `localStorage`. Set explicit `Cache-Control: private, no-store, max-age=0` and `Vary: Cookie, Authorization` on every authenticated API response so CDN/Surrogate-Key changes can never cache and leak private data.
- **Edge, Headers & SSRF Defense:** Enforce security headers (`Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`), rate-limit public/auth/mutation endpoints, restrict remote image/fetch hostnames to explicit allowlists (never wildcard `**`), and validate external URLs against private/internal IP ranges.

## 2. Database, API Efficiency & Concurrency

- **Zero N+1 & Payload Co-location:** Fetch related reference datasets in a single consolidated query, JOIN, or parallel batch (`Promise.all`) with explicit field projection (avoid `SELECT *` on wide/sensitive tables). Cache static reference data at edge or client state.
- **Atomic Concurrency, Lock Ordering & Idempotent Retries:** Perform balance, inventory, coupon, quota, or state transitions atomically via a single conditional SQL statement (`UPDATE ... SET balance = balance - $1 WHERE id = $2 AND balance >= $1`) with DB `CHECK (balance >= 0)` defense-in-depth, optimistic `version` locking, or explicit `SELECT ... FOR UPDATE`—never assume wrapping plain `SELECT` + `UPDATE` in `$transaction` prevents Lost Updates under default `READ COMMITTED`. Lock multi-row updates in deterministic sorted ID order (`ORDER BY id ASC`) inside short transactions (zero network calls inside transactions), retry SQLSTATE `40P01`/`40001`, use commutative updates (`GREATEST(...)`) for racing timestamps, and pass deterministic `Idempotency-Key` headers on payment/external retries.
- **Connection Pooling & Serverless Cost/Backup Guardrails:** Route serverless/edge DB traffic through a connection pooler with small per-container pool limits (`max: 1–3`), always releasing borrowed clients in `finally` with `ROLLBACK` on error. Guard serverless triggers/functions with explicit idempotency/exit checks and concurrency caps (`maxInstances`), bound realtime listeners with `.limit()`, store DB backups offsite/cross-account (never solely on the same volume), and enforce soft-delete/approval gates on destructive APIs.
- **Tenant Isolation & Indexing:** Enforce database-level tenant/row isolation where supported, and create explicit indexes on foreign keys, frequent filter columns, and sort timestamps.

## 3. Error Handling, Observability & Resilience

- **No Silent Failures, Fake Successes or Error Masking:** Never swallow errors via empty `catch {}` blocks, narrowed `except` clauses returning silent defaults (`null`, `0`, `[]`, `""`), hardcoded mock/fallback payloads or `200 OK` responses inside `catch` (which hide auth/upstream outages from monitoring), or lint-suppression comments (`# noqa`). Never mask missing required fields behind deep optional-chaining fallbacks (`a?.b?.c ?? 0`); fail fast at boundaries with schema validation and typed domain errors.
- **Preserve Retry, Resilience & Queue Semantics:** Never `catch`, log, and return `null`/success inside retry, backoff, or queue-consumer callbacks—always rethrow transient errors so retry and dead-letter policies execute. Never silently drop existing `retry`/`backoff`/`reconnect` wrappers when migrating drivers or SDKs; verify failover/error paths with runtime evidence or fresh-context review.
- **Safe Client Responses:** Log full structured context (error, request/route ID, safe metadata) on the server, and return generic, user-safe error messages to clients—never expose raw SQL errors, stack traces, or internal paths.
- **Non-Blocking Telemetry:** Dispatch analytics, audit logs, and webhooks asynchronously (`sendBeacon`, background queues, `after()`/waitUntil) so user responses never block on telemetry.
- **Graceful Degradation:** Provide explicit loading, empty, and fallback states so transient network/backend failures degrade cleanly instead of crashing to a blank screen.

## 4. Architecture, Modularity & Supply Chain

- **Strict 3-Layer Separation & One-Way Dependencies:**
  1. **Data Access Layer (DAL):** Isolated DB/API clients and repositories.
  2. **Domain / State Layer:** Pure business rules, validation, ports (`Protocol`/interfaces), or services—zero infrastructure imports (`prisma`, `sqlalchemy`, `fastapi`, `httpx`).
  3. **Presentation Layer:** Pure UI components receiving typed props—zero direct DB queries or raw auth secrets.
  Enforce strict inward/downward dependency direction (`UI/Adapters -> Domain/Ports -> Core`). Core/storage modules must never import upper feature modules or use late in-function imports to mask circular dependencies; inject callbacks or ports instead.
- **Canonical Wrappers (Zero Drift):** Route all tenant-scoped DB queries, auth checks, and crypto/JWT operations through the project's canonical central wrappers. Never import raw clients (`prisma`, `crypto`, `jwt`) to create parallel bypass paths.
- **Strict DRY, Deep Modules, Complexity Budgets & Root-Cause Fixes:** Search existing modules before adding new logic; consolidate shared frontend/backend domain rules into deep single-source modules (`packages/domain`) instead of parallel drifting copies, and enforce layer boundaries automatically (`dependency-cruiser`/ArchUnit). Verify exact installed SDK/API symbols deterministically (`tsc --noEmit --strict`, `pyright --strict` without `ignore-missing-imports`) rather than guessing glue code. Keep functions under `CCN <= 10` (`<= 60` lines) and source files under `~300` lines—refactor by domain cohesion (never arbitrary `*2`/`Part2` linter-appeasement splits), apply Rule of Three before abstracting (avoid 3+ boolean flag soup), and extend existing pipelines instead of adding global mutable registries + `Reset*ForTesting` hacks.
- **Zero Duct-Tape or Reward Hacking:** Never silence type/lint/test failures with `as unknown as`, `@ts-ignore`, `# type: ignore`, test `.skip`/`.only`, deleted assertions, opt-out validation flags, auth `dependency_overrides`, hardcoded test fixtures, or weakened assertions/docstrings. If specs conflict or an environment blocks progress, stop and report the blocker instead of faking green checks.
- **Immutable Keys for i18n:** Key database enums, filters, and routes by immutable ASCII identifiers (`tools`, `active`), resolving localized display text only at the UI layer.
- **Supply Chain, Repo Context & CI/CD Hygiene:** Verify every new package exists in the target language ecosystem (avoid cross-ecosystem leakage or slopsquatting), check package age/downloads/install scripts, and keep lockfiles deterministic/hash-pinned where supported. Keep repo agent instructions (`AGENTS.md`/`CLAUDE.md`) concise, human-curated, and verified against `HEAD` paths/symbols. Never trust AI self-review over deterministic typecheckers.

## 5. UI, Brand Authenticity & Accessibility

- **Intentional Visual Identity:** Derive a cohesive, domain-authentic palette, typography scale (via explicit design tokens/`DESIGN.md` where present), single-line CTAs (`whitespace-nowrap`), and subtle elevation (`shadow-sm`, crisp borders). Avoid generic AI-template clichés (default purple/indigo neon-glow gradients, `blur-3xl` glow orbs, default `Inter`-everywhere, harsh `border-white`, boilerplate bento grids).
- **WCAG 2.2 AA Accessibility & LCP Budget:** Guarantee `>= 4.5:1` contrast for body text and `>= 3:1` for large headings in every supported theme, and `>= 24×24px` minimum (`44×44px` recommended) interactive touch targets. Use semantic HTML, `<label htmlFor>` on every form control (never `placeholder`-only), visible focus indicators (never bare `outline-none` without `focus-visible:ring`), zero keyboard traps (`SC 2.1.2`), non-color status cues (`SC 1.4.1`), `role="alert"`/`aria-live` on dynamic status messages (`SC 4.1.3`), `tabIndex={0}` on scrollable regions, `role="img"` + `aria-label` on non-decorative SVGs, and descriptive `aria-label` on icon-only controls. Preserve `WCAG 2.5.3` (Label in Name): never add an `aria-label` that contradicts or omits visible text. Keep above-the-fold UI lightweight for `LCP <= 2.5s` and verify interactive accessibility in a real browser after refactors.
- **Fluid Responsive Layout:** Use fluid grid/flex containers and responsive spacing rather than hardcoded pixel widths/offsets; never hijack native mobile touch scrolling.

## 6. Testing & Pre-Flight Verification

- **Spec-Derived Critical-Path & Contract Tests:** Keep changesets focused on a single concern. Derive unit/integration tests from specs (never mirror implementation bugs or mock away the exact cross-layer boundary under test). Cover authorization boundaries, negative inputs (e.g., negative quantities, expired coupons, 503 recovery, double-submit prevention), concurrency (`Promise.all` against the same ID), and failure-path contracts. Never write shallow coverage-padding tests (`assert x is not None`, `assert True`, `expect(res).toBeDefined()`, `expect(container).toBeTruthy()`, circular mock-call checks, or blind `toMatchSnapshot()`).
- **Completion Gate:** Detect and run the project's actual checks (typecheck, linter, test discovery/full regression suite, production build). Resolve all errors before reporting done.

---

## Conditional Stack References

Read only the reference file matching technologies present in the current project:

- **React / Next.js projects:** Read [`references/react-nextjs.md`](references/react-nextjs.md) for hydration safety, `useEffect` cleanup, bundle hygiene, image config, and security headers.
- **PostgreSQL / Supabase projects:** Read [`references/postgres-supabase.md`](references/postgres-supabase.md) for RLS policy templates, pooler usage, and atomic locking patterns.
- **WebGL / Three.js / 3D Canvas projects:** Read [`references/webgl-3d.md`](references/webgl-3d.md) for GPU resource disposal, animation loop cancellation, and mobile DPR throttling.
- **CI/CD, GitHub Actions, IAM/OIDC & Dependencies:** Read [`references/cicd-supply-chain.md`](references/cicd-supply-chain.md) for slopsquatting defense, SHA-pinned workflows, `PromptPwnd` protection, and scoped OIDC trust policies.
