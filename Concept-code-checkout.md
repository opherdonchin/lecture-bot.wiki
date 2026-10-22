| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

The lecture-bot **repository** on GitHub holds the code and its full history (see [[Concept-deploying-with-git]] for repository, commit and `main`). A **checkout**, or **clone**, is a copy of that repository on one particular machine: an ordinary folder of files, plus a hidden `.git` folder holding the history and a record of which commit the files currently correspond to.

Lecture-bot has several checkouts, each with a different job:

| Checkout | Where | What it is for |
|---|---|---|
| Your development clone | `~/Repositories/lecture-bot` on your machine | Where changes are made, on branches, and proposed as pull requests. |
| The **server checkout** | `/srv/lecture-bot/code` on the production server | The code the courses run. Every course instance runs from this one folder. |
| Others | e.g. a teaching assistant's laptop | Anyone can clone the public repository. |

**The server checkout is a target, not a workspace.**

- It only ever moves to a reviewed, merged version of `main`. `publish-prod` moves it with `git fetch` and a fast-forward, or to a release tag such as `v0.3.0`.
- Nobody edits files in it or commits there. If someone did, the next deploy would refuse to run rather than overwrite their change. Until October 2026 this checkout was in fact used for development, with commits made on the server, and v0.4 ends that.
- It contains **no course data and no `.env` settings file**. Each course's settings, database and lectures live in its instance folder under `/srv/lecture-bot/instances/` (see [[Concept-course-instance]]). The checkout can therefore be updated, rolled back or even deleted and re-cloned without touching any student data.
- It does contain one thing git does not track: the `.pixi/` folder, the Python environment that `pixi install` builds from `pixi.lock`. A deploy rebuilds it when dependencies change.

**What "the server is at `3f4979a`" means:** the files in the server checkout are exactly those of commit `3f4979a`. Because it holds only tracked code, that one commit identifies everything the courses are running.

## Why we need it

Separating code (the checkout, identical everywhere, replaceable) from data (instance folders, unique, backed up) is what makes deploys and rollbacks safe. It also means any checkout of a given commit behaves the same way.

## Where it appears

- How the checkout is updated: [[Concept-deploying-with-git]], and runbook Part 3, `docs/deployment_ubuntu.md`.
- Moving the old combined folder into this layout: `docs/migration_v0.4.md`.

## Sources

- [Pro Git, chapter 2.1: getting a Git repository](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository).
