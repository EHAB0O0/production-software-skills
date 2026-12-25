# PostgreSQL & Supabase Production Reference

Load when authoring SQL schemas, migrations, queries, or Supabase integrations.

## Row-Level Security (RLS)
- Enable RLS on every public-schema table immediately upon creation:
  ```sql
  ALTER TABLE public.orders ENABLE ROW LEVEL SECURITY;
  ```
- Define explicit least-privilege policies for `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. Never rely on `USING (true)` for authenticated writes unless every authenticated user is genuinely an admin—prefer role/claim or owner checks, wrapping `auth.uid()` in a scalar subquery `(SELECT auth.uid())` so PostgreSQL evaluates it once per query (`InitPlan` `O(1)`) instead of per row (`O(N)` `Seq Scan`).
- Keep `service_role` keys strictly server-side; never expose them in `NEXT_PUBLIC_*` or client bundles.

## Pooling, Concurrency & Atomic Writes
- Use a singleton transaction/session connection pooler (e.g., PgBouncer / Supabase Supavisor port `6543`, Neon `-pooler`, RDS Proxy) with `max: 1–3` per serverless container; reserve direct port `5432` strictly for migrations and never instantiate `new Pool()` or `new PrismaClient()` inside route handlers.
- Always wrap manual `pool.connect()` transactions in `try / catch (ROLLBACK) / finally { client.release() }` so exceptions never leak `idle in transaction` sessions holding table locks.
- **Beware `READ COMMITTED` Lost Updates:** Wrapping plain `SELECT` + `UPDATE` inside `$transaction()` does **not** lock rows on read under PostgreSQL's default `READ COMMITTED`. Protect read-modify-write mutations with atomic conditional `UPDATE ... WHERE` guards + `CHECK (balance >= 0)` table constraints, optimistic `version` columns, or explicit `SELECT ... FOR UPDATE`:
  ```sql
  UPDATE public.wallets
  SET balance = balance - $1
  WHERE user_id = $2 AND balance >= $1
  RETURNING balance;
  ```
- **Deadlock Prevention & Commutative Writes:** Lock multi-row updates in deterministic sorted order (`ORDER BY id ASC FOR UPDATE`) inside short transactions (zero HTTP/network calls inside transactions), retry on SQLSTATE `40P01` (deadlock) / `40001` (serialization failure), and make racing timestamp extensions commutative (`GREATEST(pro_until, $1)`).

## Indexing
- Index every foreign key, high-selectivity filter enum, and `ORDER BY` timestamp (`CREATE INDEX CONCURRENTLY` in live production migrations).
- Use composite indexes ordered by equality columns first, range/sort columns last.
