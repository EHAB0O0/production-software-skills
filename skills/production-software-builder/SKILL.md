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

1. **Inspect Environment First:** Read repo manifests (`package.json`, `pyproject.toml`, `pubspec.yaml`, `Cargo.toml`, schema/config files) to adopt existing conventions, libraries, and verification commands.
2. **Design Before Coding:** Define data model, trust boundaries, layer separation, and error paths before editing files.
3. **Implement Cleanly:** Write modular, typed, DRY code following all tracks below.
4. **Verify Exhaustively:** Run the repo's real typecheck, lint, test, and build commands. All must pass with exit code `0`.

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
- **Preserve Retry & Queue Semantics:** Never `catch`, log, and return `null`/success inside retry, backoff, or queue-consumer callbacks—always rethrow transient errors so retry and dead-letter policies execute.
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
- **Strict DRY, Complexity Budgets & Root-Cause Fixes:** Search existing modules before adding new logic; extract repeated rules into single-source utilities instead of copy-pasting helpers. Keep functions under `CCN <= 10` (`<= 60` lines) and source files under `~300` lines—extend core behavior via wrappers/decorators rather than piling `if` branches or ad-hoc boolean flags into central functions.
- **Zero Duct-Tape or Reward Hacking:** Never silence type/lint/test failures with `as unknown as`, `@ts-ignore`, `# type: ignore`, test `.skip`/`.only`, hardcoded test fixtures, or weakened assertions/docstrings. If specs conflict or an environment blocks progress, stop and report the blocker instead of faking green checks.
- **Immutable Keys for i18n:** Key database enums, filters, and routes by immutable ASCII identifiers (`tools`, `active`), resolving localized display text only at the UI layer.
- **Supply Chain Hygiene:** Install only verified, actively maintained packages. Check existence and health before adding dependencies; keep lockfiles deterministic and synchronized.

## 5. UI, Brand Authenticity & Accessibility

- **Intentional Visual Identity:** Derive a cohesive, domain-authentic palette, typography scale, and subtle elevation (`shadow-sm`, crisp borders). Avoid generic AI-template clichés (default purple/indigo neon-glow gradients, glowing orbs, boilerplate rocket/brain bento grids).
- **WCAG AA Accessibility:** Guarantee `>= 4.5:1` contrast for body text and `>= 3:1` for large headings in every supported theme. Use semantic HTML, keyboard focus states, and descriptive `aria-label` on icon-only controls.
- **Fluid Responsive Layout:** Use fluid grid/flex containers and responsive spacing rather than hardcoded pixel widths/offsets; never hijack native mobile touch scrolling.

## 6. Testing & Pre-Flight Verification

- **Test Critical Paths & Error Contracts:** Add or update unit/integration tests covering core business rules, authorization boundaries, and executable contract-witness tests that explicitly exercise failure inputs and assert expected exceptions/errors propagate rather than being swallowed.
- **Completion Gate:** Detect and run the project's actual checks (typecheck, linter, test suite, production build). Resolve all errors before reporting done.

---

## Conditional Stack References

Read only the reference file matching technologies present in the current project:

- **React / Next.js projects:** Read [`references/react-nextjs.md`](references/react-nextjs.md) for hydration safety, `useEffect` cleanup, bundle hygiene, image config, and security headers.
- **PostgreSQL / Supabase projects:** Read [`references/postgres-supabase.md`](references/postgres-supabase.md) for RLS policy templates, pooler usage, and atomic locking patterns.
- **WebGL / Three.js / 3D Canvas projects:** Read [`references/webgl-3d.md`](references/webgl-3d.md) for GPU resource disposal, animation loop cancellation, and mobile DPR throttling.
