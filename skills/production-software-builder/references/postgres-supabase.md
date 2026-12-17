# PostgreSQL & Supabase Production Reference

Load when authoring SQL schemas, migrations, queries, or Supabase integrations.

## Row-Level Security (RLS)
- Enable RLS on every public-schema table immediately upon creation:
  ```sql
  ALTER TABLE public.orders ENABLE ROW LEVEL SECURITY;
  ```
- Define explicit least-privilege policies for `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. Never rely on `USING (true)` for authenticated writes unless every authenticated user is genuinely an admin—prefer role/claim or owner checks (`auth.uid() = user_id` or explicit admin role table/JWT claim).
- Keep `service_role` keys strictly server-side; never expose them in `NEXT_PUBLIC_*` or client bundles.

## Pooling & Atomic Writes
- Use the transaction/session connection pooler (e.g., PgBouncer / Supabase Pooler port `6543`) for serverless runtimes.
- Protect read-modify-write mutations with atomic `UPDATE ... WHERE` guards or transactions using `SELECT ... FOR UPDATE`:
  ```sql
  UPDATE public.wallets
  SET balance = balance - $1
  WHERE user_id = $2 AND balance >= $1
  RETURNING balance;
  ```

## Indexing
- Index every foreign key, high-selectivity filter enum, and `ORDER BY` timestamp (`CREATE INDEX CONCURRENTLY` in live production migrations).
- Use composite indexes ordered by equality columns first, range/sort columns last.
