| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

An **instance** is one course's running copy of lecture-bot. All instances
run the **same code**, from one checkout on the server. Everything else
belongs to one instance only:

- its settings file (`instance.env`): API key, admin password, model, ports,
  URL paths, and the location of everything below;
- its lectures (`lectures/`);
- its database of sessions, messages and grades (`data/lecture_bot.db`);
- its Moodle files and exports;
- its two services and their log files (see [[Concept-server-services]]);
- its two web paths, such as `/pml` and `/pml-admin` (see [[Concept-reverse-proxy]]).

On the server the code lives in `/srv/lecture-bot/code/`, and each
instance has a folder `/srv/lecture-bot/instances/<course>/`.

**The fallback hazard.** The app reads its settings in two steps: first the
settings its service was given (the instance's `instance.env`), then, for any
setting still missing, a file called `.env` in the folder it runs from, and
finally a built-in default. If that folder held one course's `.env`, an
instance that forgot a setting, say `DATABASE_URL`, would silently use that
course's database. So the code folder has **no** `.env` at all, and a test
checks that every example `instance.env` lists every setting, keeps its paths
inside its own folder, and shares no port, path or service with another
course. The remaining gap is that a missing setting falls back to a built-in
default inside the code folder; PR 2b of
[#16](https://github.com/opherdonchin/lecture-bot/issues/16) makes the app
refuse to start instead.

## Why we need it

Two courses, PML and Statistics, must not see or change each other's students,
grades or materials, but should not need two copies of the code either.
Upgrading the code once upgrades every course.

## Where it appears

- Example settings: `deploy/instances/statistics.env.example` and `deploy/instances/pml.env.example`.
- How to add one: runbook Part 2, `docs/deployment_ubuntu.md`.
- Scope: [#16](https://github.com/opherdonchin/lecture-bot/issues/16).

## Sources

- Scope [#16](https://github.com/opherdonchin/lecture-bot/issues/16) and
  [PR #19](https://github.com/opherdonchin/lecture-bot/pull/19).
