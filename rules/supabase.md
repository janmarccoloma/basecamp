---
paths:
  - "**/*.sql"
  - "**/supabase/**"
  - "**/api/**"
  - "**/actions/**"
---

## Supabase MCP

- Supabase MCP is connected on some projects, not all. When `mcp__supabase__*` tools are available, use them directly for database operations. When they are not, say so instead of assuming database access.
- Use `list_tables`, `execute_sql`, `apply_migration` instead of asking for manual SQL.
- Use `get_logs` and `get_advisors` for debugging before making changes.

## Database Access

- Use Supabase client directly in server components and API routes.
- Never expose the Supabase service key client-side. Use anon key with RLS only.
- Always enable Row Level Security (RLS) on every table.
- Use server-side Supabase client (`createServerClient`) for auth-gated queries.
- Use `createBrowserClient` for client-side auth and realtime. Keep data reads and writes on the server where possible.
