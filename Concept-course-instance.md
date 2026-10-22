| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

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

On the server the code lives in the [[Concept-code-checkout]] `/srv/lecture-bot/code/`, and each
instance has a folder `/srv/lecture-bot/instances/<course>/`.

**Why every setting is listed.** Each course's `instance.env` sets every setting explicitly, with paths inside its own folder. The code checkout has no settings file of its own (see [[Concept-code-checkout]]), so no course can pick up another's settings; a missing setting would fall back to a built-in default, which [scope issue #16, PR 2b](https://github.com/opherdonchin/lecture-bot/issues/16#user-content-pr-2b) turns into a startup error. Meanwhile a test checks that the example settings of every course are complete and share no folder, port, web path or service with another course.

## Why we need it

Two courses, PML and Statistics, must not see or change each other's students,
grades or materials, but should not need two copies of the code either.
Upgrading the code once upgrades every course.

## Where it appears

- Example settings: `deploy/instances/statistics.env.example` and `deploy/instances/pml.env.example`.
- How to add one: runbook Part 2, `docs/deployment_ubuntu.md`.
- Scope: [scope issue #16](https://github.com/opherdonchin/lecture-bot/issues/16).

## Sources

- [Scope issue #16](https://github.com/opherdonchin/lecture-bot/issues/16) and
  [PR #19](https://github.com/opherdonchin/lecture-bot/pull/19).
