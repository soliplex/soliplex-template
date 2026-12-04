---
icon: lucide/database-backup
---

# Database migrations

<!-- site-only -->
[:lucide-wand-sparkles: Ask the agent](../../getting-started/using-the-skill.md#migrate-databases-after-a-version-bump "The soliplex-template skill can do this for you")
{ .skill-link }

!!! note "About this page"
    This documents a stack **generated from `soliplex-template`**. A generated
    project ships its own copy of this page without this note.
<!-- endsite-only -->

<!-- site-only -->
!!! tip "Upgrading across template releases"
    These migrations are one step of bringing an older stack up to date;
    [Upgrading an existing stack](../../upgrades/index.md)
    lists the by-hand changes to its files that go with them.
<!-- endsite-only -->

## The Soliplex databases (Postgres)

The backend keeps two databases, `soliplex_agui` (thread persistence) and
`soliplex_authz` (authorization policy), and tracks their schema with
[Alembic](https://soliplex.github.io/soliplex/server/migrations/). In this
stack each application role owns its own schema, so the backend migrates
both databases itself, on startup: a `soliplex` bump that adds a revision
needs nothing more than a rebuild and a restart.

The one exception is a stack whose databases were created by soliplex 0.81 or
earlier. Those releases recorded no Alembic revision, and from 0.82 on the
backend refuses to start against such a database rather than guess its
schema:

```text
soliplex.alembic_migrations.UnstampedDatabase: agui: tables are present but
alembic_version is empty, so this database was created by soliplex 0.81 or
earlier. ...
```

Stamping them is a one-time step, after which the backend migrates them like
any other. A stack first brought up on 0.82 or later is stamped when its
databases are created, and never needs it.

### Ask, rather than assume

`scripts/migrate_soliplex_dbs.py` puts the question to the *backend image*,
so raise the soliplex image tag in `backend/Dockerfile` and rebuild first —
the script refuses an image too old to answer:

```bash
docker compose build --pull backend
uv run scripts/migrate_soliplex_dbs.py --check
```

A stack with nothing owed reports:

```text
soliplex 0.82; head b7e2f41c9d05
✓ agui: at head
✓ authz: at head
```

A database behind head is listed with the revisions it would apply, and an
unstamped one with the revision its schema matches — here, a stack created by
soliplex 0.79:

```text
soliplex 0.82; head b7e2f41c9d05
! agui: unstamped, created by soliplex 0.81 or earlier (would stamp 63edaa5987f6)
! authz: unstamped, created by soliplex 0.81 or earlier (would stamp 63edaa5987f6)
```

Checking only reads, so it is safe while the stack is up, and it exits
non-zero when anything is owed — or when a database cannot be migrated as it
stands, most often because `postgres` is not running.

### Apply them

Migrating changes the schema under the backend, so the script refuses while
the backend is running:

```bash
docker compose stop backend
uv run scripts/migrate_soliplex_dbs.py
docker compose start backend
```

It stamps any unstamped database first, with soliplex's one-time
`scripts/bootstrap_alembic_version.py`, fetched at the tag matching the
`soliplex` in the backend image. That writes the `alembic_version` row and
nothing else, detecting the revision by fingerprinting the live schema. Then
it runs `soliplex-cli database upgrade`, which brings both databases to head
in one run, committing them together. Re-running on a stack with nothing owed
reports `Nothing to migrate.` and changes nothing.

Starting the backend would apply the pending revisions too, once the
databases are stamped; running the script first reports them where you can
see them.

Back the databases up first if their threads matter. A dump taken as the
`postgres` superuser, inside its own container:

```bash
docker compose exec -T postgres sh -c \
    'PGPASSWORD=$(cat /run/secrets/postgres_password) \
     pg_dump -h localhost -U postgres -Fc soliplex_agui' > soliplex_agui.dump
```

and the same for `soliplex_authz`.

### Driving the CLI directly

The script is a wrapper over commands the backend image already has, each run
with `docker compose run --rm --no-deps backend`:

```bash
docker compose run --rm --no-deps backend \
    /app/.venv/bin/soliplex-cli database status /environment
docker compose run --rm --no-deps backend \
    /app/.venv/bin/soliplex-cli database upgrade /environment
```

`status` lists each database's applied and pending revisions, and exits
non-zero for a database which cannot be migrated as it stands (unstamped,
unreachable, or stamped by a newer release); `soliplex-cli audit databases
/environment` gives the same verdict in one line per database. The bootstrap
script is not part of the installed package, so it is fetched and run in one
throwaway container. The backend image has no `curl`, so Python fetches it.
Use the tag matching the image's `soliplex`, and drop `--dry-run` to write
the stamp:

```bash
docker compose run --rm --no-deps backend sh -c '
  /app/.venv/bin/python -c "import sys, urllib.request; urllib.request.urlretrieve(*sys.argv[1:])" \
    https://raw.githubusercontent.com/soliplex/soliplex/v0.82/scripts/bootstrap_alembic_version.py \
    /tmp/bootstrap.py &&
  /app/.venv/bin/python /tmp/bootstrap.py --installation-path /environment --dry-run'
```

### The ingester's job queue

`soliplex_ingester`, the haiku-ingester's job queue, is not an Alembic
database. The Compose startup command runs `haiku-ingester queue migrate`
before `serve`, using the queue's schema-owning role. It creates the schema
on a fresh database and applies pending migrations on an existing one;
failure prevents the ingester from serving.

The queue uses the namespace `soliplex`. When upgrading from haiku.rag before
0.97, assign existing rows to this namespace before starting the upgraded
ingester. Back up `soliplex_ingester` first, then:

```bash
docker compose stop haiku-ingester
docker compose pull haiku-ingester
docker compose run --rm --no-deps haiku-ingester sh -ec '
  export INGESTER_DB_PASSWORD="$(cat /run/secrets/ingester_db_password)"
  exec haiku-ingester --config /app/haiku.rag.yaml queue migrate'
docker compose exec -T postgres sh -c '
  export PGPASSWORD="$(cat /run/secrets/postgres_password)"
  exec psql -U postgres -d soliplex_ingester -v ON_ERROR_STOP=1' <<'SQL'
BEGIN;
UPDATE jobs SET namespace = 'soliplex' WHERE namespace = '';
UPDATE sync_state SET namespace = 'soliplex' WHERE namespace = '';
COMMIT;
SQL
docker compose up -d haiku-ingester
```

The ingester runs the published `haiku.rag-slim` image, so `pull`, not
`build --pull`, fetches the upgraded release. A stack that builds its own
ingester image instead (the commented-out `build:` block on the
`haiku-ingester` service) uses `docker compose build --pull haiku-ingester`.

This preserves queued jobs and source sync state. Keep the namespace stable
after migration. For a shared queue, stop all its ingesters and assign rows
by source id to each ingester's namespace instead of using the blanket
updates above. Fresh installations need no manual queue setup.

## The RAG vector store (LanceDB)

Each LanceDB under `rag/db/` records the haiku.rag version that last wrote it,
and haiku.rag ships an *upgrade* only for those few releases that changed the
store layout. Opening a store checks it against that set of upgrades rather
than against the release number, so **most `haiku.rag-slim` bumps need
nothing** — including bumps that skip several releases, as long as they cross
none of those upgrades.

When a bump does step over one, every store written before it has to be
migrated, and until that happens the pipeline is down rather than degraded: the
ingester crash-loops at startup and every read fails, the backend's included,
so rooms lose RAG search. Opening a store written by 0.56.0 with 0.82.1 — which
crosses three upgrades — reports:

```text
Error: Database requires migration from 0.56.0 to 0.82.1.
3 migration(s) pending. Run 'haiku-rag migrate' to upgrade.
```

A store created by the pinned image is current by definition, so a stack that
has only ever run one release has nothing to migrate.

### Ask, rather than assume

`scripts/migrate_rag_dbs.py` puts the question to the *pinned* image's
`haiku-rag` CLI for every `*.lancedb` under `rag/db/`. So bump the tag first —
the `&haiku_rag_image` anchor in `docker-compose.yml` — and then ask what it
would demand:

```bash
uv run scripts/migrate_rag_dbs.py --check
```

The answer for most bumps, and the one worth confirming rather than guessing:

```text
✓ haiku.rag.lancedb: up to date
✓ handbook.lancedb: up to date
```

When a bump does cross an upgrade, each store reports what it needs, in
haiku.rag's own words, one line per pending upgrade:

```text
! haiku.rag.lancedb: 3 migration(s) pending
    0.58.0: Move mutable document attributes into the document_meta table
    0.64.0: Rename the document_meta identity column document_id to id
    0.75.0: Index documents.id, chunks.id, chunks.document_id and …
✓ handbook.lancedb: up to date
```

Checking only reads, so it is safe while the stack is up, and it exits non-zero
when any store is behind — enough to gate a deployment or a CI job.

### Apply them

Migrating writes, and LanceDB allows a single writer, so the ingester has to be
out of the way. The script refuses while it is running rather than risking the
store:

```bash
docker compose stop haiku-ingester
uv run scripts/migrate_rag_dbs.py
docker compose start haiku-ingester
```

It migrates every store it finds; pass `--db-name` (repeatable) to select
stores by stem, e.g. `--db-name handbook` for `rag/db/handbook.lancedb`.
Migrating is idempotent — a store that needs nothing reports
`No migrations pending` and is left alone — so re-running after a partial
failure is safe, as is running it on a stack that turned out not to need it.

Some upgrades need more than the ingester stopped. Two of them, `haiku.rag`
0.113.0 and 0.114.0, rewrite the `documents` table and vacuum it with zero
retention, which fails a reader that has the store open. The backend,
`soliplex-dev` and `soliplex-provisioner` all have the stores open. Before
applying those upgrades, take the whole stack down with `docker compose down`
instead. The script still works, since its `haiku-rag` service needs no
other service running.

Back the stores up first if the corpus is expensive to rebuild. They are a bind
mount, not a volume, so a plain copy taken while the ingester is stopped is
enough:

```bash
docker compose stop haiku-ingester
cp -a rag/db rag/db.backup
```

### Driving the CLI directly

The script is a loop over two `haiku-rag` subcommands, either of which can be
run by hand on the `haiku-rag` service:

```bash
docker compose run --rm haiku-rag info --db /data/haiku.rag.lancedb
docker compose run --rm haiku-rag migrate --db /data/haiku.rag.lancedb
```

`info` is the one command a store awaiting migration still answers. It reports
the version that last wrote the store (`haiku.rag version (db)`) and either
`Database is up to date.` or the pending upgrades. Note that it exits `0` in
both cases — that is why `--check` reads its output rather than its status.

### Converter bumps (docling-serve)

Bumping `docling-serve` — the `image:` line in `docker-compose.yml`,
baked in at generation — never needs a migration: the
store layout belongs to haiku.rag, and `migrate_rag_dbs.py --check` has
nothing to say about the converter. What a bump can change is the conversion
output itself, and so where chunks begin and end.

The docling-serve release pairs with the pinned `haiku.rag-slim`.

Changes which have affected `soliplex`:

- **`docling-serve v1.32.0`** (docling 2.124.0, pinned by haiku.rag 0.83)

  Adjacent text items merge after the bump, so chunk boundaries shift.
  Existing stores stayed readable and their chunks were left as they are;
  nothing changes until a document is re-ingested. A re-ingested document
  gets new chunks with **new chunk ids**, so anything that kept an id
  from before — a saved citation, an external index — no longer resolves. A
  store that mixes documents ingested on either side of the bump works, but
  chunks them differently; re-ingest the whole corpus if consistent chunking
  matters.
