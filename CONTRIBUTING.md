# Contributing to Production Software Skills

Thank you for helping improve `production-software-builder` and `production-software-auditor`!

To prevent context bloat and keep both skills sharp and reliable for AI coding agents, every contribution must follow these standards:

## 1. Evidence-Backed Rules Only
- Every new rule or audit check must cite a concrete, real-world failure mode (e.g., a production post-mortem, CVE/OWASP advisory, benchmark analysis, or reproducible AI code review).
- Avoid vague generic advice ("write clean code", "follow best practices"). State the exact failure pattern, root cause, positive engineering rule, and how an automated auditor detects it.

## 2. Keep `SKILL.md` Lean (Progressive Disclosure)
- Keep top-level `SKILL.md` files concise, stack-agnostic, and actionable.
- Put framework- or runtime-specific patterns (e.g., React/Next.js, PostgreSQL/Supabase, WebGL/Three.js, Python/FastAPI, Flutter) inside the appropriate file under `skills/production-software-builder/references/` and link it conditionally from `SKILL.md`.
- Never duplicate rules across files or add ASCII-art banners that waste agent context tokens.

## 3. Mirror Builder Rules with Auditor Checks
- If you add a construction rule to `production-software-builder`, add the corresponding detection pattern and severity classification to `skills/production-software-auditor/references/audit-checks.md` (and update `SKILL.md` if it introduces a new top-level check).
- Keep `production-software-auditor` strictly **read-only**.

## 4. Pull Request Checklist
- [ ] Rule/check is non-duplicative and backed by real failure evidence.
- [ ] Stack-specific details live in `references/`, not top-level `SKILL.md`.
- [ ] Positive target behavior is stated clearly (avoid pure negative phrasing without the fix).
- [ ] Markdown links and file paths inside `skills/` resolve cleanly.
