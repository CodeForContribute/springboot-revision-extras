# 07 — Database migrations: Flyway (and Liquibase comparison)

## Why migrations?
- `spring.jpa.hibernate.ddl-auto=update` is convenient in dev but unsafe in prod
  (no review, no rollback, drops columns it shouldn't).
- Production schemas change over time → you need versioned, repeatable, reviewable migrations.

## Flyway in 30 seconds
- Drop SQL files in `src/main/resources/db/migration/`.
- File naming: `V<version>__<description>.sql` (e.g., `V1__create_users.sql`, `V2__add_email_to_users.sql`).
- Flyway creates a `flyway_schema_history` table to track which migrations have run.
- On app startup, Flyway runs any new migrations in order.

## Setup
```xml
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
</dependency>
```
With Spring Boot, Flyway auto-runs at startup if `flyway-core` is on the classpath and a DataSource is configured.

```properties
spring.flyway.enabled=true                           # default
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true               # for existing schemas
spring.jpa.hibernate.ddl-auto=validate               # let Flyway own DDL; JPA only validates
```

## Example migrations
`V1__create_users.sql`
```sql
CREATE TABLE users (
    id        BIGSERIAL PRIMARY KEY,
    name      VARCHAR(64) NOT NULL,
    email     VARCHAR(120) NOT NULL UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT now()
);
```

`V2__add_role_to_users.sql`
```sql
ALTER TABLE users ADD COLUMN role VARCHAR(32) NOT NULL DEFAULT 'USER';
```

`V3__seed_admin.sql`
```sql
INSERT INTO users (name, email, role) VALUES ('admin', 'admin@x.com', 'ADMIN');
```

## Versioned vs Repeatable migrations
- **Versioned (`V1__...`)** — runs once. Immutable.
- **Repeatable (`R__view_user_summary.sql`)** — re-runs whenever the file's checksum changes. Used for views, stored procs, seed data.

## What's in `flyway_schema_history`
| version | description | type | script | checksum | success |
|---------|-------------|------|--------|----------|---------|
| 1 | create users | SQL | V1__create_users.sql | hash | t |
| 2 | add role | SQL | V2__add_role_to_users.sql | hash | t |

If you change a versioned script's content, the checksum mismatches → Flyway refuses to start. Fix: revert + add a new V<n+1>.

## Useful CLI / Maven commands
```bash
mvn flyway:info        # what's applied vs pending
mvn flyway:validate    # checksum check
mvn flyway:migrate     # apply pending
mvn flyway:repair      # fix history table (after a failed migration)
mvn flyway:baseline    # mark current state as baseline (for adopting Flyway on legacy DB)
```

## Liquibase — the alternative
| | Flyway | Liquibase |
|-|--------|-----------|
| Format | SQL files (DB-native) | YAML/JSON/XML changesets (DB-agnostic) |
| Rollback | Paid feature (Teams) | Built-in (you write the rollback) |
| Learning curve | Low (just SQL) | Higher (DSL) |
| Conditional logic | Limited | Rich (preconditions, contexts) |
| Adoption | Most Spring Boot starter projects | Older/enterprise codebases |

Both work fine; pick one and stick with it.

## Best practices
- Tiny migrations (one logical change per file) → easier to review and roll back manually.
- Always BACKWARDS COMPATIBLE for live deploys (add column NOT NULL with DEFAULT, drop later).
- Don't edit a versioned migration after it's run anywhere.
- Run migrations in a dedicated step in CI/CD before code deploys.
- For zero-downtime deploys, follow the **expand → migrate data → contract** pattern.

## Gotchas Shrayansh-style interview Qs
- "What if a migration fails halfway?" → most DDL is auto-committed in MySQL (no rollback); use Postgres for transactional DDL. After a failure: fix DB manually + `flyway:repair`.
- "How do you handle multiple instances starting at once?" → Flyway acquires a DB lock; only one runs migrations.
- "Can you skip a migration?" → No (and you shouldn't). Mark a baseline if needed.
