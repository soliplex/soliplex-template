# Move to soliplex 0.95

Part of [Upgrading an existing stack](index.md).

**Walk this rung with the `v0.26` skill release** —
its generator produces the rung's end state. The stack being upgraded names
the release that generated it in its own `[tool.soliplex-template]` manifest —
use that one when climbing *from* an older shape.

```bash
uv run <skill>/scripts/skill_versions.py upgrade v0.26
```

This rung moves the stack to soliplex `0.95` (whose moving image tag now
carries `0.95.2`), `haiku.rag`-slim `0.116.0` and the `0.122` web client,
which together let the concierge's about-room ask for room requests with an
A2UI form. What changes:

- the releases: soliplex from the moving `0.94` image tag to `0.95`, and
  the ingester from `haiku.rag`-slim `0.114.1` to `0.116.0`. soliplex 0.95.2
  is the first 0.95 release that pairs with `0.116.0` (0.95 pairs with
  `0.114.1`, 0.95.1 with `0.115`), so the host-side constraint starts at
  `0.95.2`
- no Alembic migration: soliplex 0.95 leaves both Soliplex databases as
  0.94 left them
- one RAG store migration, `haiku.rag` 0.116.0, which drops the
  `position` and `self_ref` indexes of each store's `document_items` table.
  It rewrites no rows and does not vacuum, so it is quick. Apply it by hand
  before the stack starts again (step 4)
- the web client: frontend `0.121` to `0.122`, the first client that draws
  A2UI surfaces (forms) inside a reply and sends their actions back
- soliplex 0.95's new `meta.run_input_fixups` setting, which
  `soliplex-concierge` 0.17 uses to turn a submitted A2UI form into a
  message for the about-room's agent
- docling-serve stays at `v1.39.0`: `haiku.rag` 0.116.0 pins the same
  docling releases as 0.114.1
- the generated `AGENTS.md` and `docs/` pages name the new releases
  (`docs/architecture/backend.md`, `docs/installation.md`,
  `docs/operations/frontend.md`), and the frontend page says what the 0.122
  client needs

Where a step differs, it says which kind of stack it means:

- a **stack with the concierge** has a `soliplex-concierge` line in
  `backend/requirements.txt`, and an `about-<project>` room

Skip the steps that do not apply. Each names what the current template has;
compare against a stack the rung's release generates.

1. **Stop the stack** with `docker compose down`, and back up `rag/db/`
   (see [Before you start](index.md#before-you-start)). This rung changes no
   Postgres database, so no backup is needed there beyond your usual one.

2. **Bump the releases.**

    - the `FROM` line in `backend/Dockerfile`: `soliplex-postgres:0.94`
      becomes `soliplex-postgres:0.95` (and in `tui/Dockerfile`, if the stack
      ships the TUI, `soliplex-tui:0.94` becomes `soliplex-tui:0.95`)
    - the ingester image in `docker-compose.yml` (the `&haiku_rag_image`
      anchor): `haiku.rag-slim:0.114.1` becomes `haiku.rag-slim:0.116.0`
    - the `FROM` line in `nginx/Dockerfile`: `frontend-web:0.121` becomes
      `frontend-web:0.122`
    - the manifest in `pyproject.toml`: `soliplex_image_tag = "0.95"`,
      `soliplex_dev_constraint = ">= 0.95.2, < 0.96"`,
      `haiku_rag_version = "0.116.0"`, and `frontend_version = "0.122"`
    - the `soliplex` requirement in the root and package `pyproject.toml`
      files: `>= 0.95.2, < 0.96`; then run `uv lock` in each project that
      has a `uv.lock` (usually the root only)

    The two `/v0.121.1+112/` examples in `nginx/nginx.conf`'s comments
    become `/v0.122.0+113/`. Where the stack's `AGENTS.md` and `docs/`
    pages name the old releases, update them too, or refresh them from the
    reference stack.

3. **In a stack with the concierge, move it to 0.17.** Concierge 0.17
   needs soliplex 0.95, and brings the A2UI request form. Its
   `create_gitea_issue` tool now takes a typed request in place of
   `title`, `body` and `request_type`, so the about-room's configuration
   and prompt must be installed afresh with it.

    1. Raise the pin. In `backend/requirements.txt`, change the
       `soliplex-concierge` line's version (for example
       `soliplex-concierge[truststore]==0.15` to `==0.17`), and in
       `backend/pyproject.toml` too, if it pins one there. The installer keeps an existing requirement as it is, so
       raise it first: an older concierge leaves the backend without
       `soliplex_a2ui`, and the restarted backend refuses
       `installation.yaml`.

    2. Re-run the installer with `--force`, using the
       [`soliplex-concierge-installer`](https://github.com/soliplex/soliplex-concierge/releases/tag/installer-skill-latest)
       skill from soliplex-concierge's `v0.17` release, with the flags the
       room was first installed with (`--owner` / `--repo`,
       `--with-truststore`, `--room-id`, ...). A stack with Gitea needs no
       `--owner` / `--repo`: the installer detects it. If the installer
       stops over an explicit `skill_configs` allow-list that lacks
       `soliplex-docs`, add `--confirm-skill-allow-list`. Preview with
       `--dry-run` first:

        ```bash
        uv run <installer-skill>/scripts/install_concierge.py \
            --stack-dir . --version 0.17 --force --dry-run
        ```

        `--force` overwrites the about-room's `room_config.yaml` and
        `prompt.txt`: carry over any edits you made to them by hand. The
        dry run should report `installation: meta.run_input_fixups: added`.
        Applied, the installer adds the room's `room_request_form` tool,
        drops `soliplex-concierge-room` from the room's skills, refreshes
        the `soliplex-docs` skill and `scripts/gitea_issues.py`, and merges
        `meta.run_input_fixups` (`soliplex_a2ui.apply_user_action`) into
        `backend/environment/installation.yaml`.

    3. Remove the retired `soliplex-concierge-room` skill. Concierge 0.17
       no longer ships or installs it, and a re-run leaves an older copy
       in place. Delete `backend/environment/skills/soliplex-concierge-room/`
       and, if `installation.yaml` lists it under `skill_configs`, that
       entry:

        ```yaml
          - skill_name: "soliplex-concierge-room"
            kind: "filesystem"
        ```

4. **Rebuild the images, then migrate the RAG stores** while the stack is
   still down:

    ```bash
    docker compose --profile '*' build --pull
    uv run scripts/migrate_rag_dbs.py --check
    ```

    `--check` runs the new `haiku-rag` image against each store under
    `rag/db/`, and should report one pending migration for every store:

    ```text
    ! haiku.rag.lancedb: 1 migration(s) pending
        0.116.0: Drop the document_items.position and document_items.self_ref indexes
    ```

    Apply it to every store:

    ```bash
    uv run scripts/migrate_rag_dbs.py
    ```

    Its closing hint to start the ingester again is for upgrades that
    stop only the ingester: leave the stack down until step 6. Re-running
    the script is safe: a store that is already current reports
    `No migrations pending`. The migration keeps every document and chunk;
    the dropped indexes' files go at the store's next vacuum.

5. **Check the Soliplex databases.** soliplex 0.95 adds no migration, so
   both stay at 0.94's head. To confirm, start Postgres alone, since the
   check has to connect to it:

    ```bash
    docker compose up -d --wait postgres
    uv run scripts/migrate_soliplex_dbs.py --check
    ```

    It should report both databases at head (`6fc1ea379a76`), with nothing
    pending.

6. **Start the stack** with `docker compose up -d`, then
   [**Check it**](index.md#check-it), and commit. The audit should show both
   databases `OK (6fc1ea379a76)`. A RAG search in a room confirms that the
   backend reads the migrated stores. Reload the page first, so the browser
   fetches the new client.

    In a stack with the concierge, a backend that reports healthy has
    loaded `installation.yaml`'s `meta.run_input_fixups`, so
    `soliplex_a2ui` is installed. Check the A2UI form in the frontend: in the `about-<project>` room, ask for access to a private
    room (a new-room request goes to `request_room` first, and may create
    the room outright). The reply should show a request form; submit it,
    and the agent should file the request as a Gitea issue and give you
    its link.
