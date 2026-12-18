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

1. **Inspect Environment First:** Read repo manifests (`package.json`, `pyproject.toml`, `pubspec.yaml`, `Cargo.toml`, schema/config files) and live source exports—never trust stale `docs/` or `README.md` over actual code. Keep context scoped via targeted search.
2. **Design Before Coding:** Define data model, trust boundaries, layer separation, and error paths before editing files.
3. **Implement Cleanly:** Write modular, typed, DRY code following all tracks below. For wide multi-file renames/migrations, use deterministic AST codemods (`ast-grep`, `jscodeshift`, `libcst`) and verify zero stale references remain across templates, configs, and tests.
4. **Verify Exhaustively:** Keep edits scoped (`git diff --stat`), remove any temporary `reproduce_*`/`debug_*` scratch scripts, and run the repo's real typecheck, lint, test discovery/full regression suite, and build commands. All must pass with exit code `0`.

---

## 1. Zero-Trust Security, Secrets & Access Control

- **Secrets Hygiene:** Load all keys, tokens, and admin credentials strictly from environment variables or a secret manager. Never hardcode passwords, fallback admin logins, or private keys in source files or client bundles.
- **Server-Side AuthN & AuthZ (Anti-IDOR):** Authenticate the caller and verify resource ownership/role on the server in every mutation and private read endpoint. Client UI guards are UX only, never security.
- **Boundary Validation:** Validate and sanitize every untrusted input (JSON body, query params, headers, file uploads) at the server boundary with a strict schema validator (e.g., Zod, Pydantic, Valibot) before business logic or DB calls.
- **Session & Token Lifecycle:** Refresh access tokens proactively before expiry (e.g., at 75% lifespan) or delegate to an official Auth SDK. Store session credentials in `HttpOnly`, `Secure`, `SameSite=Strict` (or `Lax` where OAuth requires) cookies rather than `localStorage`.
- **Edge, Headers & SSRF Defense:** Enforce security headers (`Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`), rate-limit public/auth/mutation endpoints, restrict remote image/fetch hostnames to explicit allowlists (never wildcard `**`), and validate external URLs against private/internal IP ranges.

## 2. Database, API Efficiency & Concurrency

- **Zero N+1 & Payload Co-location:** Fetch related reference datasets in a single consolidated query, JOIN, or parallel batch (`Promise.all`) with explicit field projection (avoid `SELECT *` on wide/sensitive tables). Cache static reference data at edge or client state.
- **Atomic Concurrency & Idempotent Retries:** Perform balance, inventory, quota, or state transitions atomically in a single conditional SQL statement (`UPDATE ... SET balance = balance - $1 WHERE id = $2 AND balance >= $1`) or inside a transaction with row locks (`SELECT ... FOR UPDATE`). Never use racy check-then-act sequences. Pass deterministic `Idempotency-Key` headers/tokens on payment and external mutation calls so retries never duplicate side effects.
- **Connection Pooling:** Route serverless/edge DB traffic through a connection pooler rather than opening raw per-invocation TCP connections.
- **Tenant Isolation & Indexing:** Enforce database-level tenant/row isolation where supported, and create explicit indexes on foreign keys, frequent filter columns, and sort timestamps.

## 3. Error Handling, Observability & Resilience

- **No Silent Failures or Error Masking:** Never swallow errors via empty `catch {}` blocks, narrowed `except` clauses that return silent defaults (`null`, `0`, `[]`, `""`), or lint-suppression comments (`# noqa`) that violate the function's error contract. Never mask missing required fields behind deep optional-chaining fallbacks (`a?.b?.c ?? 0`); fail fast at boundaries with schema validation and typed domain errors.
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
- **Strict DRY, Complexity Budgets & Root-Cause Fixes:** Search existing modules before adding new logic; extract repeated rules into single-source utilities instead of copy-pasting helpers. Verify exact SDK/API types and signatures from installed definitions/docs rather than guessing migration glue code. Keep functions under `CCN <= 10` (`<= 60` lines) and source files under `~300` lines—extend core behavior via wrappers/decorators rather than piling `if` branches or ad-hoc boolean flags into central functions.
- **Zero Duct-Tape or Reward Hacking:** Never silence type/lint/test failures with `as unknown as`, `@ts-ignore`, `# type: ignore`, test `.skip`/`.only`, hardcoded test fixtures, or weakened assertions/docstrings. If specs conflict or an environment blocks progress, stop and report the blocker instead of faking green checks.
- **Immutable Keys for i18n:** Key database enums, filters, and routes by immutable ASCII identifiers (`tools`, `active`), resolving localized display text only at the UI layer.
- **Supply Chain & CI/CD Hygiene:** Verify every new package exists in the target language ecosystem (avoid cross-ecosystem leakage or slopsquatting), check package age/downloads/install scripts, and keep lockfiles deterministic/hash-pinned where supported. Never trust AI self-review over deterministic typecheckers (`tsc --noEmit --strict`, `mypy --strict`).

## 5. UI, Brand Authenticity & Accessibility

- **Intentional Visual Identity:** Derive a cohesive, domain-authentic palette, typography scale (via explicit design tokens/`DESIGN.md` where present), single-line CTAs (`whitespace-nowrap`), and subtle elevation (`shadow-sm`, crisp borders). Avoid generic AI-template clichés (default purple/indigo neon-glow gradients, `blur-3xl` glow orbs, default `Inter`-everywhere, harsh `border-white`, boilerplate bento grids).
- **WCAG AA Accessibility:** Guarantee `>= 4.5:1` contrast for body text and `>= 3:1` for large headings in every supported theme. Use semantic HTML, `<label htmlFor>` on every form control (never `placeholder`-only), keyboard focus (`tabIndex={0}` on scrollable regions), `role="img"` + `aria-label` on non-decorative SVGs, and descriptive `aria-label` on icon-only controls. Preserve `WCAG 2.5.3` (Label in Name): never add an `aria-label` to a link/button that contradicts or omits its visible text. Re-run functional E2E tests after any accessibility refactor.
- **Fluid Responsive Layout:** Use fluid grid/flex containers and responsive spacing rather than hardcoded pixel widths/offsets; never hijack native mobile touch scrolling.

## 6. Testing & Pre-Flight Verification

- **Test Critical Paths & Error Contracts:** Keep changesets focused on a single concern. Add or update behavior-verifying unit/integration tests covering core rules, authorization boundaries, and executable contract-witness tests that exercise failure inputs (never shallow coverage-padding tests like `assert x is not None`, `assert True`, or mock-call tautologies).
- **Completion Gate:** Detect and run the project's actual checks (typecheck, linter, test discovery/full regression suite, production build). Resolve all errors before reporting done.

---

## Conditional Stack References

Read only the reference file matching technologies present in the current project:

- **React / Next.js projects:** Read [`references/react-nextjs.md`](references/react-nextjs.md) for hydration safety, `useEffect` cleanup, bundle hygiene, image config, and security headers.
- **PostgreSQL / Supabase projects:** Read [`references/postgres-supabase.md`](references/postgres-supabase.md) for RLS policy templates, pooler usage, and atomic locking patterns.
- **WebGL / Three.js / 3D Canvas projects:** Read [`references/webgl-3d.md`](references/webgl-3d.md) for GPU resource disposal, animation loop cancellation, and mobile DPR throttling.
- **CI/CD, GitHub Actions, IAM/OIDC & Dependencies:** Read [`references/cicd-supply-chain.md`](references/cicd-supply-chain.md) for slopsquatting defense, SHA-pinned workflows, `PromptPwnd` protection, and scoped OIDC trust policies.
