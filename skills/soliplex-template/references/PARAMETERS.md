# Generator parameters

All parameters are supplied via a JSON file (`--params`) and/or `--interactive`.
Anything omitted falls back to the default below. `ollama_base_url` is the only
value with no usable default — it must be provided.

Run `uv run scripts/generate_soliplex_project.py --print-defaults` to dump the current defaults
as JSON.

## Shortcut spellings (skill invocation)

When the skill is invoked as `/soliplex-template …`, options may be pre-answered
inline to skip the matching prompt. The vocabulary lives in
[`assets/aliases.json`](../assets/aliases.json) (the single source of truth —
not re-listed here):

- `key=value` — set a parameter, where `key` is any parameter name in the table
  below **or** a friendly alias from `aliases` (e.g. `project=` → `project_name`,
  `ollama=` → `ollama_base_url`). Two are special and set the target
  directory rather than a template parameter: `where=` / `output_dir=` sets
  `--out` (that directory *is* the project), and `in=` / `parent_dir=` sets
  `--parent` (the project is created inside it, named for `project_name`).
- `<group>=default` — accept the defaults for a whole `groups` set and skip its
  prompt, e.g. `ports=default` or `models=default`.
- `force`, `git=no`, `secrets=no` — the `--force`, `--no-git`, and
  `--no-generate-secrets` flags.

Anything not supplied inline is prompted for. **No parameter is a secret:**
since #244, the ingester control plane's bearer is generated into
`.secrets/ingester_bearer.gen` (alongside the db passwords); older params
files carrying `ingester_token` are rejected with a pointer at the file.

## CLI arguments (not template parameters)

| Argument | Meaning |
|----------|---------|
| `--out DIR` | Target directory for the new project — this directory *is* the project. Required to generate, unless `--parent` is given. |
| `--parent DIR` | Create the project *inside* `DIR`, in a directory named for `project_name` (e.g. `--parent ~/stacks` with `project_name: acme` → `~/stacks/acme`). Mutually exclusive with `--out`; `DIR` may already hold other projects. |
| `--params FILE` | JSON object of parameter overrides. |
| `--interactive` | Prompt for each parameter on stdin (blank keeps the default). |
| `--force` | Allow writing into a non-empty target directory. With `--parent` this refers to the project directory, not the parent — a parent holding other projects is always fine. |
| `--generate-secrets` / `--no-generate-secrets` | Run `scripts/generate_secrets.py` in the new project after scaffolding. **Default: enabled**; pass `--no-generate-secrets` to skip. |
| `--no-git` | Skip `git init` / initial commit. |
| `--disable-gpg-sign` | Pass `commit.gpgsign=false` for the initial commit. Default: respect the host git config. |
| `--print-defaults` | Print default parameters as JSON and exit. |

## Parameters

| Parameter | Default | Notes / validation | Where it lands |
|-----------|---------|--------------------|----------------|
| `project_name` | `soliplex-dojo` | derived `package_name` must be a valid Python identifier, and must not be `soliplex` itself — that name is reserved and rejected (see Notes) | compose `name:`, `pyproject.toml` `[project] name`, `README.md` |
| `setup_id` | `<project_name>-conf` | derived if unset | `installation.yaml` `id:` |
| `nginx_http` | `9000` | int 1–65535, unique among host ports | compose host port, `README.md` |
| `nginx_https` | `9443` | int, unique | compose host port, TUI public-url, Gitea `ROOT_URL` port, `README.md` |
| `ingester_port` | *(unpublished)* | opt-in: set an int host port 1–65535 (unique) to publish the control plane directly; absent = compose-network only | compose host port |
| `docling_port` | *(unpublished)* | opt-in, same rule | compose host port |
| `postgres_port` | *(unpublished)* | opt-in, same rule | compose host port |
| `backend_port` | *(unpublished)* | opt-in, same rule (the backend has no default publish) | compose host port |
| `gitea_http_port` | *(unpublished)* | opt-in, same rule (include_gitea only; web use needs none — nginx serves `/gitea/`) | compose host port |
| `gitea_ssh_port` | *(unpublished)* | opt-in, same rule (include_gitea only; set for git-over-SSH clones from the host) | compose host port |
| `server_name` | `<project_name>.localhost` | derived if unset | `nginx.conf` `server_name`, TUI public-url, Gitea `ROOT_URL` host, derived `tls_subject` |
| `tls_subject` | `/C=US/ST=State/L=City/O=Soliplex/CN=<server_name>` | derived if unset | `nginx/Dockerfile` self-signed cert subject |
| `ollama_base_url` | *(required)* | non-empty | `.env` |
| `chat_model` | `gpt-oss:latest` | — | `installation.yaml` `default_chat` |
| `chat_model_alt` | `gpt-oss:20b` | — | `installation.yaml` `alternate_chat` |
| `title_model` | `gpt-oss:latest` | — | `installation.yaml` `title` |
| `rag_embed_model` | `qwen3-embedding:4b` | — | both `haiku.rag.yaml` files |
| `rag_embed_dim` | `2560` | int; must match the embedding model | both `haiku.rag.yaml` files |
| `rag_qa_model` | `gpt-oss:latest` | — | `backend/environment/haiku.rag.yaml` |
| `chunk_size` | `256` | int | both `haiku.rag.yaml` files |
| `agui_db` | `soliplex_agui` | SQL identifier; ≠ `authz_db` | `installation.yaml` DB URIs, `postgres/config/init.sh` (role **and** database) |
| `authz_db` | `soliplex_authz` | SQL identifier; ≠ `agui_db` | `installation.yaml` DB URIs, `postgres/config/init.sh` |
| `soliplex_image_tag` | `0.95` | `latest`, `<major>.<minor>` (moving), or `<major>.<minor>.<patch>` (exact); the release must satisfy `soliplex_dev_constraint` | `FROM` in `backend/Dockerfile` (`ghcr.io/soliplex/soliplex-postgres`) and `tui/Dockerfile` (`ghcr.io/soliplex/soliplex-tui`); `AGENTS.md`, `docs/architecture/backend.md` |
| `soliplex_dev_constraint` | `>= 0.95.2, < 0.96` | non-empty | the `soliplex` requirement in `pyproject.toml` and `src/<package>/pyproject.toml` (host-side and dev-mode work) |
| `haiku_rag_version` | `0.116.0` | non-empty; must satisfy the `haiku.rag-slim` range the `soliplex_image_tag` release requires (extracted per-release pins in the sibling `version_pairings.toml`) | the `haiku-ingester` `image:` in `docker-compose.yml` (the `&haiku_rag_image` anchor) |
| `docling_serve_variant` | `cpu` | one of `cpu`, `base`, `cu128`, `cu130` | composed into the `docling-serve` `image:` in `docker-compose.yml` (docling-serve/README.md) |
| `docling_serve_version` | `v1.39.0` | `v<major>.<minor>.<patch>`, or `latest` for `cpu`/`base` only (the CUDA variants are version-tag-only upstream); must pair with the pinned `haiku_rag_version` | same |
| `frontend_version` | `0.122` | `latest`, `<major>.<minor>` (moving), `<major>.<minor>.<patch>` or `<major>.<minor>.<patch>-<build>` (exact); a `v…` release tag is refused, with the image tag to use | `FROM` in `nginx/Dockerfile` (`ghcr.io/soliplex/frontend-web`, the published web client); `AGENTS.md` |
| `auth_mode` | *(unset)* | **deprecated**: `no-auth` is accepted with a warning and ignored; `auth` is refused, pointing at `scripts/oidc_providers.py` | nothing: a generated stack always starts with no OIDC provider (`auth_systems: []`), and so without authentication; add providers with `scripts/oidc_providers.py` before `stack-init` and the first `up` |
| `include_gitea` | `false` | bool (`true`/`false`, or `yes`/`no`/`1`/`0`) | adds the opt-in gitea service (postgres-backed, nginx `/gitea/` on 9443, `gitea_db_password` secret) plus `scripts/init_gitea.py` (run after `up`; `--admin-user NAME` adds a web-UI login, `--push-to-gitea` sets `origin` to a Gitea repo over SSH and pushes the initial commit); omitted entirely when false |
| `include_tui` | `false` | bool (`true`/`false`, or `yes`/`no`/`1`/`0`) | adds the opt-in `tui` service (web TUI proxied by nginx at `/tui/`) plus the `tui/` build context; omitted entirely when false |
| `enable_sandbox` | `false` | bool (`true`/`false`, or `yes`/`no`/`1`/`0`) | lets the `bubble-sandbox` skill run code: emits the `security_opt` block (`seccomp`, `apparmor` and `systempaths` unconfined) on `backend` and `soliplex-dev` live; when false the block ships commented out, and `add_room.py` refuses (and `list --project-dir` skips) room templates that configure the skill, such as `sandbox` |
| `docs_dir` | `rag/docs` | relative path inside the project | compose ingester bind mount; created at generation time |
| `puid` | *(host `os.getuid()`)* | derived if unset; positive int < 2³¹ (an explicit `0`/root is rejected) | `.env` `PUID`; compose `build.args`, service `user:`, postgres tmpfs |
| `pgid` | *(host `os.getgid()`)* | derived if unset; positive int < 2³¹ | `.env` `PGID`; same places as `puid` |

## Derived values

- `setup_id` ← `<project_name>-conf` when not supplied.
- `server_name` ← `<project_name>.localhost` when not supplied, so each generated
  stack gets its own browser origin (per-stack cookie/origin isolation). Gitea's
  `SSH_DOMAIN` deliberately stays `localhost` so `git clone` works on hosts that
  don't resolve `*.localhost`.
- `tls_subject` ← `/C=US/ST=State/L=City/O=Soliplex/CN=<server_name>` when not supplied.
- `puid` / `pgid` ← the host operator's `os.getuid()` / `os.getgid()` when not
  supplied (an auto-detected `0`/root falls back to `1000`). These land in `.env`
  as `PUID` / `PGID`; Compose reads them for every built image's `build.args`, the
  `user:` overrides, and the postgres tmpfs ownership, so the containers run as —
  and the generated `.secrets/*.gen` files (mode `0600`) are owned by — that
  uid/gid. Set them explicitly to run on a deploy host whose login uid differs
  from the runtime service account. **Changing them later requires rebuilding the
  built images** (`docker compose build`), since the uid is baked in at build
  time. See `operations/secrets.md` in the generated project's docs.
- `package_name` ← `project_name` lower-cased with hyphens turned into underscores.
  This is the **import name** of the generated package, so it must be a valid
  Python identifier (and not a keyword); generation fails otherwise.
  It names both levels of the project directory
  (`src/<package_name>/src/<package_name>/`), and lands in that project's
  `pyproject.toml` (`[tool.hatch.build.targets.wheel]`), the backend
  `PYTHONPATH` in `docker-compose.yml`, the `.gitignore` rule that keeps
  sibling checkouts out of the stack's repo, and the dotted names referenced
  from `installation.yaml` (`app_router_operations`, commented `meta:`
  examples) and `rooms/custom/room_config.yaml` (`tool_name`).

## The generated project as an installable library

Every entry under the stack's `src/` is a self-contained project directory,
and the scaffolded one is `src/<package_name>/`: a `pyproject.toml` declaring
a build backend (`hatchling`) plus a `dev` dependency group, the package
itself at `src/<package_name>/`, and a `tests/unit/` tree. So
`cd src/<package_name> && uv sync && uv run pytest` works there, and works
identically in any repo the stack owner later clones alongside it.

The stack root keeps its own `pyproject.toml`, but only as a tooling
environment (`soliplex-cli`, the docs site) and the home of the
`[tool.soliplex-template]` generation manifest — it builds nothing
(`[tool.uv] package = false`).

The backend bind-mounts the whole `./src` tree read-only and puts *this*
project's package directory on `PYTHONPATH` as
`/app/src/<package_name>/src` — no image rebuild needed to edit the custom
code, and `/app/src` itself is deliberately not an import root. The bundled
`tools.greeting` tool and `views.router` FastAPI router are referenced by
dotted name from the Soliplex config (which is why those config files are
Mako templates).

## The generated project's documentation site

The scaffolded project also ships its own [Zensical](https://zensical.org) docs
site under `docs/` (with a `zensical.toml`), paralleling this template repo's
own site but with the project's parameters substituted in (name, ports,
`package_name`, …). `zensical` is added to the project's `dev` dependency group,
so the owner can build or preview it locally:

```bash
uv run zensical serve     # preview at http://localhost:8000
uv run zensical build     # static site under site/ (gitignored)
```

No publishing workflow is generated (the owner's eventual repository URL is
unknown at generation time).

## Notes

- **A stack cannot be named `soliplex`** — `validate()` rejects it, so
  generation fails with `ReservedPackageName` and writes nothing:

    ```text
    error: project_name='soliplex' yields package name 'soliplex', which is
    the Soliplex distribution's own import name. ...
    ```

    The check is on the derived `package_name` against
    `RESERVED_PACKAGE_NAMES`, so every spelling that collapses onto it
    (`Soliplex`, `SOLIPLEX`) is caught too. The default is `soliplex-dojo`.

    Why it is blocked rather than merely discouraged: the generated package
    has no `__init__.py`, so it does not replace the installed `soliplex`
    distribution — it *merges* with it as a namespace portion, and being first
    on `PYTHONPATH` its demo `tools.py` and `views.py` shadow the real
    `soliplex.tools` and `soliplex.views` **subpackages**. A module is not a
    package, so every import beneath them fails:

    ```text
    ModuleNotFoundError: No module named 'soliplex.views.installation';
    'soliplex.views' is not a package
    ```

    Top-level modules the generated package does not define (such as
    `soliplex.main`) still resolve from the installed release, so the damage
    is partial and would otherwise surface as runtime import errors rather
    than as an obvious failure at startup. The name also collides with
    dev-mode, where `scripts/src_projects.py clone` puts a checkout of
    Soliplex at `src/soliplex/` — the directory the stack's own project would
    occupy.

- Container-internal ports (backend `8000`, TUI `8002`, and the internal nginx
  `9000`/`9443`) are fixed; the port parameters set only the **host-published**
  side of each mapping.
- `agui_db` / `authz_db` are used as both the Postgres role name and the
  database name (the template uses identical names for each).
- The model parameters all resolve via `ollama_base_url` (the default Ollama
  provider — the template pins no other; a hosted OpenAI-compatible provider
  is a post-generation edit, see `references/INFERENCE_PROVIDERS.md`): `chat_model`, `chat_model_alt`,
  `title_model`, `rag_qa_model` (chat-style) and
  `rag_embed_model` (embedding). `rag_embed_dim` and `chunk_size` are in the
  `models` shortcut group but are **not** model names — `rag_embed_dim` must
  match the embedding model's vector dimension. The skill's interview probes
  each chosen model for responsiveness against `ollama_base_url` *before*
  generating (see `references/GENERATION.md`); after the stack is up, `soliplex-cli audit
  ollama` / `soliplex-cli ollama pull` verify and repair the models the install
  references.
- The set of rooms is **fixed at generation time** (the template's `room_paths`
  list is not parameterized). To add a room to a *generated* stack afterwards,
  use `scripts/add_room.py` — it renders a bundled room template into
  `backend/environment/rooms/<id>/` and splices the `room_paths` entry; see
  `references/ROOMS.md` (*Adding a room to an existing stack*).
- The backend `soliplex` release is the tag of the published images
  (`soliplex_image_tag`). Choose it from the tags on GHCR
  (`ghcr.io/soliplex/soliplex-postgres`) rather than guessing — follow a
  series (e.g. `0.85`) or pin one release (e.g. `0.85.3`); the skill's
  interview step (see `references/GENERATION.md`) lists them for you. Extra PyPI packages for
  the backend go in the generated `backend/requirements.txt`, not a
  parameter.
- `soliplex_backend_constraint` and `soliplex_tui_constraint` are gone: a
  `params.json` that still sets them is refused, with a hint naming their
  replacements (`soliplex_image_tag`, `soliplex_dev_constraint`).
