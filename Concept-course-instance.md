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

On the server each instance has a folder,
`/srv/lecture-bot-instances/<course>/` in the current proposal (the name is
under discussion in [PR #19](https://github.com/opherdonchin/lecture-bot/pull/19)).

**The fallback hazard.** The app reads its settings in two steps: first the
settings its service was given (the instance's `instance.env`), then, for any
setting still missing, a file called `.env` in the code folder. Today that
`.env` belongs to Statistics. So an `instance.env` that forgets, say,
`DATABASE_URL` would silently make PML write to the Statistics database.
For now the guard is a test that checks the example settings file lists every
setting. The planned fix (PR 2b of
[#16](https://github.com/opherdonchin/lecture-bot/issues/16)) is to stop the
app falling back at all.

## Why we need it

Two courses, PML and Statistics, must not see or change each other's students,
grades or materials, but should not need two copies of the code either.
Upgrading the code once upgrades every course.

## Where it appears

- Example settings for PML: `deploy/instances/pml.env.example`.
- How to add one: runbook section 24, `docs/deployment_ubuntu.md`.
- Scope: [#16](https://github.com/opherdonchin/lecture-bot/issues/16).

## Sources

- Scope [#16](https://github.com/opherdonchin/lecture-bot/issues/16) and
  [PR #19](https://github.com/opherdonchin/lecture-bot/pull/19).
