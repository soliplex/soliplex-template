# Move to soliplex 0.94

Part of [Upgrading an existing stack](index.md).

**Walk this rung with the `v0.25` skill release** —
its generator produces the rung's end state. The stack being upgraded names
the release that generated it in its own `[tool.soliplex-template]` manifest —
use that one when climbing *from* an older shape.

```bash
uv run <skill>/scripts/skill_versions.py upgrade v0.25
```

This rung moves the stack to soliplex `0.94` (whose moving image tag now
carries `0.94.1`), `haiku.rag`-slim `0.114.1` and the `0.121` web client.
What changes:

- the releases: soliplex from the moving `0.93` image tag to `0.94`, and
  the ingester from `haiku.rag`-slim `0.112.0` to `0.114.1`
- one Alembic migration, recorded in both Soliplex databases: soliplex 0.94
  moves to AG-UI protocol 1.0, which has no `THINKING_*` events, and the
  migration deletes the stored ones from existing thread runs in
  `soliplex_agui`. Its downgrade does not restore them, so back up first.
  The backend applies it itself on startup
- two RAG store migrations, `haiku.rag` 0.113.0 and 0.114.0, which must be
  applied by hand before the stack starts again (step 5):
    - 0.113.0 stores a PDF's or image's original file in the store and
      drops the stored page images
    - 0.114.0 rewrites the stored originals as lance blobs, hashed with
      SHA-256
- docling-serve: `v1.38.2` to `v1.39.0`, the release `haiku.rag` 0.113.1 and
  later pair docling with
- the web client: frontend `0.117` to `0.121`. Move it together with
  soliplex: 0.121 speaks AG-UI protocol 1.0, as soliplex 0.94 does, and its
  PDF viewer opens a citation at its passage through 0.94's new document
  `/file` and `/boxes` routes
- nginx's DNS resolver comes from an `NGINX_RESOLVER` environment entry
  (Docker's `127.0.0.11` by default) instead of being hard-coded, so the
  stack can run under podman
- a `.gitattributes` file at the stack root checks out text files with LF
  line endings on every platform, so that the files the containers read
  stay intact when the stack is cloned on Windows
- the generated `AGENTS.md`, service `README.md` files and `docs/` pages
  have been revised

!!! warning "Nothing may have a RAG store open while it migrates"

    Both RAG store migrations rewrite the `documents` table and vacuum it
    with zero retention. Stop every service that opens the stores, not just
    the ingester: the backend, `soliplex-dev` and `soliplex-provisioner`
    read them too. The steps below keep the whole stack down until the
    stores are migrated.

Skip the steps that do not apply. Each names what the current template has;
compare against a stack the rung's release generates.

1. **Stop the stack** with `docker compose down`, and back up the Postgres
   databases and `rag/db/` (see [Before you start](index.md#before-you-start)).
   Back up both: this rung deletes rows from `soliplex_agui` and rewrites
   every RAG store, and neither change can be undone.

2. **Bump the releases.**

    - the `FROM` line in `backend/Dockerfile`: `soliplex-postgres:0.93`
      becomes `soliplex-postgres:0.94` (and in `tui/Dockerfile`, if the stack
      ships the TUI, `soliplex-tui:0.93` becomes `soliplex-tui:0.94`)
    - the ingester image in `docker-compose.yml` (the `&haiku_rag_image`
      anchor): `haiku.rag-slim:0.112.0` becomes `haiku.rag-slim:0.114.1`
    - the `docling-serve` image in `docker-compose.yml`: the `v1.38.2` tag
      becomes `v1.39.0` (for example `docling-serve-cpu:v1.39.0`)
    - the `FROM` line in `nginx/Dockerfile`: `frontend-web:0.117` becomes
      `frontend-web:0.121`
    - the manifest in `pyproject.toml`: `soliplex_image_tag = "0.94"`,
      `soliplex_dev_constraint = ">= 0.94, < 0.95"`,
      `haiku_rag_version = "0.114.1"`, `docling_serve_version = "v1.39.0"`,
      the `v1.39.0` tag in `docling_serve_image`, and
      `frontend_version = "0.121"`
    - the `soliplex` requirement in the root and package `pyproject.toml`
      files: `>= 0.94, < 0.95`; then run `uv lock` in each project that
      has a `uv.lock` (usually the root only)

    The two `/v0.117.0+106/` examples in `nginx/nginx.conf`'s comments
    become `/v0.121.1+112/`. Step 3 below changes the same file.

3. **Make nginx's resolver configurable.** In `docker-compose.yml`, give
   the `nginx` service an `environment:` entry, after its `secrets:` list:

    ```yaml
        environment:
          NGINX_RESOLVER: ${NGINX_RESOLVER:-127.0.0.11}
    ```

    In the same service's `command:`, check that the variable is set,
    beside the existing check for the `ingester_bearer` secret, and render
    it with the bearer in a single `sed`:

    ```sh
            test -n "$$NGINX_RESOLVER" || {
                echo "error: NGINX_RESOLVER is empty" >&2
                exit 1
            }
            sed -e "s|@@INGESTER_BEARER@@|$$(cat /run/secrets/ingester_bearer)|g" \
                -e "s|@@RESOLVER@@|$$NGINX_RESOLVER|g" \
                /etc/nginx/nginx.conf > /tmp/nginx.conf
    ```

    Then, in `nginx/nginx.conf`, replace the `resolver` line:

    ```nginx
        resolver @@RESOLVER@@ valid=10s ipv6=off;
    ```

    Under Docker nothing needs setting. Under podman, set `NGINX_RESOLVER`
    in `.env` to the `nameserver` address in the `nginx` container's
    `/etc/resolv.conf`, such as `10.89.0.1`. The generated `AGENTS.md`
    ("nginx's resolver") covers this, and the podman alternative for the
    `postgres` service's `/var/run/postgresql` tmpfs line. The reference
    stack also carries comments explaining both.

4. **Add `.gitattributes`** at the stack root, holding:

    ```text
    * text=auto eol=lf
    ```

    and commit it. A clone made before this file existed keeps its line
    endings until its files are checked out again.

5. **Rebuild the images, then migrate the RAG stores** while the stack is
   still down:

    ```bash
    docker compose --profile '*' build --pull
    uv run scripts/migrate_rag_dbs.py --check
    ```

    `--check` runs the new `haiku-rag` image against each store under
    `rag/db/`, and should report both pending migrations for every store:

    ```text
    ! haiku.rag.lancedb: 2 migration(s) pending
        0.113.0: Store originals, delete page images
        0.114.0: Store originals as lance blobs
    ```

    Apply them. One run applies both, in order, to every store:

    ```bash
    uv run scripts/migrate_rag_dbs.py
    ```

    The script only checks that the ingester is stopped. With the stack
    down, every service that opens the stores is stopped too, which these
    two migrations need. Its closing hints (stop the ingester before
    applying, start it again afterwards) are written for upgrades that
    need only the ingester out of the way: ignore them here, and leave the
    stack down until step 9. Re-running the script is safe: a store that is
    already current reports `No migrations pending`.

    The migrations keep every document and chunk. A store's size on disk
    drops, since the page images are gone and the vacuum discards old
    versions.

6. **Optionally, store the originals of existing documents.** The 0.113.0
   migration drops the stored page images, and documents ingested before
   it have no stored original. Until they get one, they have no visual
   grounding, soliplex 0.94's new
   `GET /v1/rooms/{room_id}/documents/{document_id}/file` route returns
   404 for them, and the 0.121 web client cannot open their citations in
   its PDF viewer. To fetch each original from its source again, for every
   store:

    ```bash
    docker compose run --rm haiku-rag rebuild --originals --db /data/<store>.lancedb
    ```

    Only PDFs and images have an original to store. A store holding only
    text sources (Markdown, reStructuredText, HTML) reports
    `Stored the original of 0 documents.` with `Skipped: none`: there is
    nothing to do, and this step can be skipped for it. A document whose
    source file has changed since it was ingested gets no original.
    Re-ingesting it fixes that.

7. **Check the configuration you changed by hand.** The generated files
   need nothing more, but `haiku.rag` 0.113 refuses one setting:

    - `haiku.rag.yaml` (either copy): `processing.conversion_options.generate_page_images`
      is gone, and a config carrying it fails to load
    - `haiku.rag` hooks and code reading the store: a document's
      `original_md5` is now `original_sha256` (since 0.114), and
      `Document.docling_pages` / `get_page_images` are gone (since 0.113)
    - OIDC providers: `accepted_azp_list` still loads in 0.94, but is
      deprecated in favor of `accepted_client_ids`

8. **Check the Soliplex databases.** Both are behind by the 0.94 revision,
   `6fc1ea379a76`: it deletes the `THINKING_*` events from `soliplex_agui`,
   and only records the revision in `soliplex_authz`. With the default
   configuration the backend applies it when it starts. To see what is owed
   first, start Postgres alone, since the check has to connect to it:

    ```bash
    docker compose up -d --wait postgres
    uv run scripts/migrate_soliplex_dbs.py --check
    ```

    It should report both databases one migration behind:

    ```text
    soliplex 0.94.1; head 6fc1ea379a76
    ! agui: 1 migration(s) pending
        6fc1ea379a76  soliplex-v0.94
    ! authz: 1 migration(s) pending
        6fc1ea379a76  soliplex-v0.94
    ```

    A stack that configured a migration policy drives its own migrations;
    see [the migrations reference](../users/operations/migrations.md). The
    migration deletes rows from `run_event`, so on a database holding many
    threads, the backend's first start takes longer than usual.

9. **Start the stack** with `docker compose up -d`, then
   [**Check it**](index.md#check-it), and commit. `docker compose up` pulls
   the new docling-serve image itself. The audit should show both databases
   `OK (6fc1ea379a76)`, and `migrate_soliplex_dbs.py --check` should report
   both at head. A RAG search in a room
   confirms that the backend reads the migrated stores. To check the new
   client and the 0.94 document routes together, open one of the answer's
   citations: for a document with a stored original, the PDF viewer opens
   at the cited passage. Reload the page first, so the browser fetches the
   new client.
