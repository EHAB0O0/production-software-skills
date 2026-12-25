# React & Next.js Production Reference

Load when building or refactoring React or Next.js applications.

## Hydration & Lifecycle
- **Deterministic Initial Render:** Keep `window`, `localStorage`, `navigator`, `Math.random()`, and bare `new Date().toLocaleString()` out of the initial SSR render tree. Specify explicit `locale` and `timeZone` via `Intl.DateTimeFormat`, use valid HTML nesting (never `<div>` inside `<p>` or `<button>`), and use `useSyncExternalStore` with `getServerSnapshot` (or `useEffect` / `{ ssr: false }`) for browser stores. Never mask hydration mismatches with `suppressHydrationWarning`.
- **Effect Hygiene:** Memoize unstable object/function dependencies (`useCallback`, `useMemo`) to prevent infinite re-render loops. Never trap large datasets inside `useCallback`/closures registered on long-lived external listeners (store mutable data in `useRef`), and cap unbounded state arrays updated by intervals/listeners. Always return a cleanup function for event listeners (`AbortController` `{ signal }`), timers (`clearInterval`/`clearTimeout`), subscriptions, and async `fetch` calls.
- **Server vs. Client Boundaries & Composition Slots:** `"use client"` marks a network and hydration boundary (still SSR'd, and every import inside it ships in the client bundle). Keep data fetching, secrets, and heavy dependencies in Server Components or Route Handlers; push `"use client"` to interactive leaves and pass heavy Server Components into Client shells (e.g., Modals/Tabs) via `children` Composition Slots rather than importing them directly inside a Client file.
- **Behavior-Contract UI Testing:** Verify critical flows with role-based E2E/integration tests (`getByRole`, `getByLabelText`) covering double-submit disabled states, `503`/network failure recovery, and `role="alert"` screen-reader announcements—never rely on circular hook mocks, `expect(container).toBeTruthy()`, or blind `toMatchSnapshot()`.

## Performance & Bundle Hygiene
- **Tree-Shaken Imports:** Import named symbols (`import { Shield } from 'lucide-react'`), never namespace barrels (`import * as Icons`) or full utility libraries (`import _ from 'lodash'`).
- **Image Optimization & Domain Allowlist:** Prefer `next/image` with explicit sizes/priority on LCP images. Restrict `images.remotePatterns` in `next.config.*` to exact trusted hostnames—never use `hostname: '**'`.

## Security Headers (`next.config.*`)
Configure explicit response headers via `async headers()` or middleware:
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- Scoped `Content-Security-Policy` matching actual script/style/connect origins.
