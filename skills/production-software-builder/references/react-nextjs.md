# React & Next.js Production Reference

Load when building or refactoring React or Next.js applications.

## Hydration & Lifecycle
- **Deterministic Initial Render:** Keep `window`, `localStorage`, `navigator`, `Math.random()`, and bare `new Date().toLocaleString()` out of the initial SSR render tree. Specify explicit `locale` and `timeZone` via `Intl.DateTimeFormat`, use valid HTML nesting (never `<div>` inside `<p>` or `<button>`), and use `useSyncExternalStore` with `getServerSnapshot` (or `useEffect` / `{ ssr: false }`) for browser stores. Never mask hydration mismatches with `suppressHydrationWarning`.
- **Effect Hygiene:** Memoize unstable object/function dependencies (`useCallback`, `useMemo`) to prevent infinite re-render loops. Never trap large datasets inside `useCallback`/closures registered on long-lived external listeners (store mutable data in `useRef`). Always return a cleanup function for event listeners, timers, subscriptions, and async `fetch` calls (`AbortController` / cancellation flag).
- **Server vs. Client Boundaries:** Keep data fetching, secrets, and heavy dependencies in Server Components or Route Handlers; add `'use client'` only at interactive leaf components.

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
