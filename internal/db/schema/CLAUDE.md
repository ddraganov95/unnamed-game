# Schema

These SQL files are embedded with `go:embed` and run by `db.InitSchema` on every server start, in one transaction, in lexical path order:

`01_tables` → `02_functions` → `04_triggers` → `05_seeds` → `06_indexes`

Because they run every time, every file must be safe to run again on an existing database:

- Tables: `CREATE TABLE IF NOT EXISTS`. To change an existing table, append an idempotent statement to that table's file (`ADD COLUMN IF NOT EXISTS`, `DROP COLUMN IF EXISTS`, ...). Editing the `CREATE TABLE` alone does nothing on a database that already has the table.
- Functions: `CREATE OR REPLACE FUNCTION`. Changing a function's arguments or return type needs a `DROP FUNCTION IF EXISTS` first.
- Triggers: drop before create, or use `CREATE OR REPLACE TRIGGER`.
- Seeds: `INSERT ... ON CONFLICT DO NOTHING`.
- Number new files so they sort after the files they depend on.

Check a change by running the server twice against the same database, or with `TEST_DB_NAME=... go test ./internal/db/`.

This setup is planned to be replaced by Goose migrations. Update this file when that happens.
