# Production Software Skills

> **مهارات هندسة وبناء البرمجيات الإنتاجية (للذكاء الاصطناعي والوكلاء البرمجيين):**  
> حزمة مفتوحة المصدر تضم مهارتين متكاملتين مُقطّرتين من أكثر من 100 دراسة فشل إنتاجي، تقارير أمان عالمية، ومراجعات هندسية — **تتطور أسبوعياً بشكل مستمر** بناءً على أحدث تقارير الأمان ومراجعات الكود لمنع كوارث الـ Vibe Coding وبناء برمجيات آمنة وقابلة للتوسع من المرة الأولى.

A production engineering skill pack for AI coding agents (**Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Cline**, etc.), distilled from 100+ real-world production post-mortems, OWASP advisories, and senior codebase audits.

---

## Quick Install

Install both skills at once using the Vercel Skills CLI:

```bash
npx skills add Ehab-Qasem/production-software-skills
```

Or install individually:

```bash
npx skills add Ehab-Qasem/production-software-skills --skill production-software-builder
npx skills add Ehab-Qasem/production-software-skills --skill production-software-auditor
```

---

## Continuously Evolving (Weekly Updates)

> **تحديث تلقائي مستمر:** هذه المهارات ليست ثابتة؛ تخضع لدورة تقطير أسبوعية آلية (كل جمعة) لفحص أحدث تقارير الحوادث (`Post-mortems`)، ثغرات `CVEs`، ومراجعات الكود المولّد بالذكاء الاصطناعي ودمج الأنماط الحقيقية الجديدة فقط.

Both skills are **actively maintained and continuously evolved** on an automated weekly distillation cycle:
- Real-world AI coding failure modes are harvested continuously from production post-mortems, security advisories/CVEs, and live codebase audits.
- Only net-new, evidence-backed failure modes and sharper audit detection patterns are merged—keeping `SKILL.md` concise while placing stack-specific details in `references/`.

Pull the latest rules anytime:

```bash
npx skills update
```

---

## Included Skills

| Skill | Purpose | Architecture |
| :--- | :--- | :--- |
| **[`production-software-builder`](skills/production-software-builder/SKILL.md)** | Governs how an agent designs, writes, and refactors code cleanly on the first pass. | Stack-agnostic core + conditional `references/` |
| **[`production-software-auditor`](skills/production-software-auditor/SKILL.md)** | Strict **read-only** Red-Team auditor that inspects codebases across 9 vectors and delivers an evidence-backed `A–F` report. | 9-Vector protocol + [`references/audit-checks.md`](skills/production-software-auditor/references/audit-checks.md) |

---

## The 9 Production Engineering Tracks & Audit Vectors

1. **Zero-Trust Security & Secrets:** Zero hardcoded passwords/keys, environment-only secrets, SSRF/URL validation, narrow domain allowlists (no wildcard `**`), and HTTP security headers.
2. **Server-Side AuthN/AuthZ (Anti-IDOR) & Session Lifecycle:** Verify identity and resource ownership on every server route, validate inputs with strict schemas (Zod/Pydantic), and use `HttpOnly`/`Secure`/`SameSite` cookies with proactive token refresh.
3. **Database Concurrency, Pooling & RLS:** Zero N+1 waterfalls, connection pooling for serverless, atomic SQL updates (`WHERE balance >= $1`) or `SELECT ... FOR UPDATE`, explicit FK/filter indexes, and least-privilege Row-Level Security.
4. **Error Handling & Resilience:** Zero empty `catch {}` blocks, server-side structured logging without leaking raw SQL/stack traces to clients, non-blocking telemetry, and graceful offline/loading fallbacks.
5. **3-Layer Architecture, DRY & Supply Chain:** Strict separation of Data Access Layer (DAL), Domain/State Layer, and pure UI Presentation; modular files (`< 300` lines); root-cause fixes over boolean patches; immutable i18n keys; and verified lockfile dependencies (anti-slopsquatting).
6. **Intentional UI & WCAG AA Accessibility:** Domain-authentic palettes (eliminating generic purple/indigo neon-glow AI slop), `>= 4.5:1` contrast, semantic HTML with `aria-label`, and fluid responsive layouts without mobile scroll hijacking.
7. **Stack-Specific Runtime Safety (Progressive Disclosure):** Conditionally loaded references so the agent pays zero context bloat on unrelated stacks:
   - [`react-nextjs.md`](skills/production-software-builder/references/react-nextjs.md) — Hydration safety, `useEffect` cleanup, tree-shaken imports, `next/image`, security headers.
   - [`postgres-supabase.md`](skills/production-software-builder/references/postgres-supabase.md) — Least-privilege RLS templates, PgBouncer/pooler port `6543`, atomic SQL updates, concurrent indexing.
   - [`webgl-3d.md`](skills/production-software-builder/references/webgl-3d.md) — Explicit `dispose()` + `forceContextLoss()`, `cancelAnimationFrame`, mobile DPR cap (`<= 1.5`), reduced-motion fallbacks.
8. **Testing & Automated Pre-Flight:** Unit/integration tests on critical paths plus verified exit code `0` on the repo's real `typecheck`, `lint`, `test`, and `build` commands.
9. **Evidence-Backed Reporting (`auditor`):** Strict read-only enforcement, stack-aware `N/A` handling, exact `file:line` citations, and objective `A–F` severity gates.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request—all new rules must be backed by real production failures, CVEs, or reproducible audits, and must keep `SKILL.md` lean.

## License

Released under the [MIT License](LICENSE).
