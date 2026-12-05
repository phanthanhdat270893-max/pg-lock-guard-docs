# pg-lock-guard — Zero-Dependency PostgreSQL Migration Lock & Downtime Auditor

Prevent production PostgreSQL outages before they merge. `pg-lock-guard` statically analyzes SQL migration files (`Prisma`, `Alembic`, `Supabase`, `Flyway`, `Rails`, raw SQL) against **12 real PostgreSQL lock & table-rewrite hazards**, generates **GitHub Actions SARIF 2.1.0** inline PR annotations, and outputs copy-pasteable **zero-downtime 2-step SQL rewrites**.

## 12 Production Outage Rules (`PG001`–`PG012`)
- `PG001` (`CRITICAL` / `SHARE`): `CREATE INDEX` without `CONCURRENTLY`
- `PG002` (`HIGH` / `ACCESS EXCLUSIVE`): `DROP INDEX` without `CONCURRENTLY`
- `PG003` (`CRITICAL` / `SHARE ROW EXCLUSIVE`): `ADD FOREIGN KEY` without `NOT VALID`
- `PG004` (`HIGH` / `ACCESS EXCLUSIVE`): `ADD CHECK` constraint without `NOT VALID`
- `PG005` (`CRITICAL` / `ACCESS EXCLUSIVE`): `ALTER COLUMN TYPE` full table rewrite
- `PG006` (`HIGH` / `ACCESS EXCLUSIVE`): `SET NOT NULL` full table scan
- `PG007` (`CRITICAL` / `ACCESS EXCLUSIVE`): `ADD COLUMN` with volatile `DEFAULT` (`gen_random_uuid()`, `random()`, `clock_timestamp()`)
- `PG008` (`HIGH` / `ACCESS EXCLUSIVE`): Destructive `DROP` / `RENAME` breaking rolling deploys
- `PG009` (`MEDIUM` / `LOCK_QUEUE_PILEUP`): DDL without `SET lock_timeout` guard
- `PG010` (`CRITICAL` / `ACCESS EXCLUSIVE`): `TRUNCATE` or `VACUUM FULL`
- `PG011` (`HIGH` / `ACCESS EXCLUSIVE`): Inline `UNIQUE` / `PRIMARY KEY` index build
- `PG012` (`CRITICAL` / `RUNTIME_ERROR`): `CONCURRENTLY` inside `BEGIN ... COMMIT`

## Quick Start
```bash
pip install -e .
pytest
pg-lock-guard migrations/ --format html --output audit_report.html
```

---
**[Get Full Zero-Dependency CLI + GitHub Action + HTML/SARIF Reporters ( One-Time) ->](https://datphantom.gumroad.com/l/pg-lock-guard)**
