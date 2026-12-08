---
icon: lucide/concierge-bell
---

# Concierge room

Add self-service room requests to a stack: an `about-<project>` room where users
ask for new rooms, and each request is filed as a Gitea issue for an
administrator to act on. This builds on
[Work with Gitea](work-with-gitea.md) — you need the in-stack Gitea provisioned.

## Prerequisites

- A stack with Gitea provisioned (see [Work with Gitea](work-with-gitea.md)),
  including the tracking repo and an access token.[^1]
- The `soliplex-template` skill installed in your agent (see
  [First steps](01-first-steps.md)).

## 1. Install the concierge extension

Install the
[`soliplex-concierge-installer`](https://github.com/soliplex/soliplex-concierge/releases/tag/installer-skill-latest)
skill into your agent. (When you run it in the next step, it also fetches the
`soliplex-docs` skill the room depends on.)

## 2. Add the `about-<project>` room

Ask your agent — using the `soliplex-concierge-installer` skill — to wire
concierge into your stack, pointed at your Gitea owner and repo. The skill runs
its bundled `install_concierge.py` (previewing with `--dry-run`, then
applying), which creates the **`about-<project>`** room — hosting the
`room_request_form` and `create_gitea_issue` tools and the `soliplex-docs`
skill — and merges the matching `installation.yaml` entries. Among them is
`meta.run_input_fixups`, which turns a submitted request form into a message
for the room's agent; it needs soliplex 0.95 or later.

## 3. Rebuild the backend

`install_concierge.py` adds the `soliplex-concierge` package to
`backend/requirements.txt` and `backend/pyproject.toml`, adds the `GITEA_HOST`
/ `GITEA_ACCESS_TOKEN` entries to `.env`, and writes the room, its skill and
the `installation.yaml` entries under `backend/environment/`. It also writes
the administrator's `scripts/gitea_issues.py`
(see [Resolve room requests](concierge-admin.md)). (On a stack old
enough to have no `backend/requirements.txt`, it edits the `uv add` block in
`backend/Dockerfile` instead.) Rebuild and restart the backend to pick up the
new dependency and configuration:

```bash
docker compose up -d --build backend
```

The `about-<project>` room then appears in the room list.

## 4. Request a room

Open the `about-<project>` room and ask for a new one, e.g.:

> Please open a room called "research" for the research team.

The room's agent shows a request form in its reply, filled in with what you
have already said, and asks for the rest: the documents the room should draw
from, who should have access, and any tools or skills it should provide.
Submit the form, and the agent files the request with its
`create_gitea_issue` tool and gives you the issue's link. The form needs a web
client that draws A2UI surfaces (`frontend-web` 0.122 or later); answering in
text instead works too.

## 5. Confirm the request in Gitea

In the Gitea web UI, open the tracking repo's **Issues** — your request is
there, labelled `new-room`, ready for an administrator to act on.

## Where next

An administrator reviews these requests, creates the room with the
`soliplex-template` skill, and resolves the issue — using the
`soliplex-concierge-admin` skill. See
[Resolve room requests](concierge-admin.md).

Back to [Next steps](04-next-steps.md).

[^1]: The concierge can file against any Gitea repository, so your stack need
    not run its own `gitea` service at all. If you use an **external** Gitea
    repository, ensure the token you supply has **Write** access to the repo:
    a read-only token can open issues but Gitea silently drops their labels,
    so requests would arrive untagged.
