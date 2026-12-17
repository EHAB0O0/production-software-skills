# React & Next.js Production Reference

Load when building or refactoring React or Next.js applications.

## Hydration & Lifecycle
- **Deterministic Initial Render:** Keep `window`, `localStorage`, `navigator`, `Math.random()`, and locale-dependent `new Date()` out of the initial SSR render tree. Guard client-only branches behind a `useEffect` mounted flag or dynamic import with `{ ssr: false }`.
- **Effect Hygiene:** Memoize unstable object/function dependencies (`useCallback`, `useMemo`) to prevent infinite re-render loops. Always return a cleanup function for event listeners, timers, `AbortController`, and subscriptions.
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
