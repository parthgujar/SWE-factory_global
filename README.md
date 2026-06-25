# SWE-factory_global

Project in factory **SWE-factory**.

This is an independent nested repository (own `.git` + Gitea remote `origin`, GitHub push-mirror). It holds:

| Directory | Contents |
|-----------|----------|
| `sessions/` | Session transcripts; one artifact stream per session (`sessions/<session_id>/<date>.md`) |
| `ultraflows/` | Artifacts from single ultraflow runs (`ultraflows/<name>/…`) |
| `uberflows/` | Artifacts from uberflows — chained ultraflows (`uberflows/<name>/…`) |

Terminology: **ultraflow** = single workflow; **uberflow** = a chain of ultraflows.

Everything committed under this project is pushed to this repo's `main` on Gitea and mirrored to GitHub while the project is the active OpenCode workspace.
