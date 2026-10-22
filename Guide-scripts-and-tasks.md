| | |
|---|---|
| **Kind** | guide |
| **Status** | understood |

## What this guide covers

Lecture-bot has two kinds of runnable thing:

- **Scripts**, files in `scripts/` (Python `.py` or shell `.sh`), each doing
  one job.
- **Pixi tasks**, short names defined in `pixi.toml`, so you can type
  `pixi run test` instead of a long command. Many tasks just run a script.
  Pixi also provides the right Python and packages, so always run things
  through it, from the repository root.

The descriptions below are from each script's own help text and code at
commit `27ad1bd`. They are a map, not a specification.

## Running the apps

| Task | Script | What it does |
|---|---|---|
| `pixi run serve` | `serve_student.sh` | Start the student app. Systemd runs this on the server ([[Concept-server-services]]). |
| `pixi run admin-serve` | `serve_admin.sh` | Start the admin app. |
| `pixi run dev`, `admin-dev` | same, with auto-reload | Run an app locally while developing. |
| `pixi run init-db` | `init_db.py` | Create the database tables, or add newer columns to an existing database. Safe to rerun. |
| `pixi run test` | (pytest) | Run the test suite. Required before proposing a change. |

## Deploying and syncing with the server

| Task | Script | What it does |
|---|---|---|
| `pixi run publish-prod` | `publish_production.sh` | Deploy merged `main` to the server and restart the courses ([[Concept-deploying-with-git]]). Rewritten in [PR #19](https://github.com/opherdonchin/lecture-bot/pull/19). |
| `pixi run sync-dev` | `sync_dev_environment.sh` | Copy production data (database, lectures, logs) to this machine for local testing. Also copies server `docs/` and `prompts/` into the repository, which [scope issue #16, PR 2c](https://github.com/opherdonchin/lecture-bot/issues/16#user-content-pr-2c) will remove. |

## Preparing lectures

| Script | What it does |
|---|---|
| `convert_pptx_to_md.py`, `convert_ipynb_to_md.py`, `convert_vtt_to_md.py`, `convert_qmd_to_md.py` | Turn slides, notebooks, Zoom transcripts and Quarto handouts into the markdown the tutor reads. [Scope issue #18](https://github.com/opherdonchin/lecture-bot/issues/18) makes these a format-keyed family. |
| `build_lecture_package.py` | Build a lecture folder's markdown files from its sources, and optionally generate the minutes and rubric with OpenAI. |
| `generate_lecture_artifacts.py` | The OpenAI calls that generate minutes and rubrics; used by the build. |

## The tutor prompt

| Script | What it does |
|---|---|
| `generate_current_tutor.py` | Regenerate the runtime tutor prompt from `docs/tutor_specification.md`; `--activate` makes it live. |
| `bootstrap_archive.py`, `import_historical_archive.py` | Load the current and historical prompts and specifications into the database's archive. One-time, safe to rerun. |
| `replay_tutor_packets.py` | Re-send recorded tutor calls from real sessions to another model, to compare models or prompts. |

## Sessions and grades

| Script | What it does |
|---|---|
| `list_sessions.py` | List recent sessions with activity counts. |
| `export_session_package.py` | Export one session, with its prompts and lecture files, for review. |
| `export_investigation_package.py` | Export several sessions of one lecture as an investigation bundle. |
| `prepare_moodle_grade_import.py` | Check Moodle submission ZIPs and build one grade-import CSV across lectures. The current grading route. |
| `grade_moodle.py` | The older single-ZIP version (`pixi run grade-moodle`). |

The export and listing scripts read the database and lectures from the code
folder rather than from an instance's settings; [scope issue #16, PR 2b](https://github.com/opherdonchin/lecture-bot/issues/16#user-content-pr-2b) fixes that.

## HILD tooling

| Script | What it does |
|---|---|
| `HILD/scripts/session_context.sh` | Collect the plan, journal, git state and open issues at the start of an agent session. |
| `HILD/scripts/wiki_status.py` | Build this wiki's [[Status-board]] and flag code pages whose code has changed. |
