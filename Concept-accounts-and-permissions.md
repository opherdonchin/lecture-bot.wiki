| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

On a Linux server every file and folder has an **owner** (one account), a **group**, and three sets of permissions: what the owner may do, what members of the group may do, and what everyone else may do. Each set is some combination of **read**, **write**, and, for folders, **enter** (`x`). Permissions are often written as numbers: `7` = read+write+enter, `5` = read+enter, `6` = read+write, `4` = read, `0` = nothing. So a folder with mode `2755` lets its owner do everything (`7`), the group read and enter (`5`), and others read and enter (`5`). The leading `2` (*setgid*) makes new files inside inherit the folder's group.

A program runs **as** an account and can do exactly what that account may do.

### The accounts

| Account | Who or what | Used for |
|---|---|---|
| `opher` | you, the **deployment user** | logging in by SSH, installing, deploying, editing settings; `sudo` when needed |
| `lecturebot` | the **service account** (no login) | running the student and admin apps |
| `root` | the administrator | anything done with `sudo` |
| `appops` | a **group**, containing `opher` and `lecturebot` | sharing access between you and the services |

`sudo` runs one command as `root`, after your password. A **sudoers rule** lets one account run one exact command as root without a password; lecture-bot has two per course (see [[Concept-server-services]]).

### Who owns and writes what

| Location | Owner | Group (`appops`) may | Written by |
|---|---|---|---|
| `/srv/lecture-bot/code`, the [[Concept-code-checkout]], including `.pixi/` | `opher` | read | `opher` only, during setup and deploys |
| `/srv/lecture-bot/instances/<course>/` (database, lectures, exports) | `lecturebot` | read and write | the services while running; you, for lecture packages and exports |
| `…/instances/<course>/instance.env` (settings and secrets) | `opher` | read (mode `0640`; others nothing) | you; systemd reads it when starting the services |
| `/var/log/lecture-bot/` | `lecturebot` | read | the services |
| `/etc/systemd/system/lecture-bot@*.service`, `/etc/nginx/…`, `/etc/sudoers.d/…` | `root` | — | you, with `sudo` |

The principle: **code is written by the deployer and only read by the services; data is written by the services.** The services never need to write code, so they are not allowed to.

### When each account acts

- **Install** (runbook Part 1–2): you, with `sudo`, create the accounts and the root-owned folders `/srv/lecture-bot` and `instances/`, hand `code/` to yourself, create each instance folder owned by `lecturebot`, and install units, nginx and sudoers. As yourself you clone the repository, build the Pixi environment and write `instance.env`.
- **Running:** systemd starts each course's two services as `lecturebot`. They read the code and `.pixi/` (allowed: group read), read their settings, and read and write only their own instance folder and logs.
- **Updating** (`publish-prod`): as you, over SSH, git moves the checkout to the new version and Pixi installs exactly what `pixi.lock` lists; then the script resets the code's permissions to *group may read, not write*, and restarts the services through your sudoers rule.

## What went wrong in October 2026, and the fix

The checkout and `.pixi/` were created with folder mode `2775`: the group could **write**. Since `lecturebot` is in the group, the running services could write anywhere in the code. Python, when it imports a module, saves a compiled copy (a `.pyc` file in a `__pycache__` folder next to the source) to speed up the next start, if it is allowed to. So the services wrote 138 such files into the code, owned by `lecturebot`. The next deploy, running as you, tried to reset permissions on every file in `.pixi/`, was refused on those files (you cannot change permissions on files you do not own), and stopped before restarting the services.

The fix ([PR #27](https://github.com/opherdonchin/lecture-bot/pull/27)) removes the cause: the code is made **read-only to the group** (`2755` folders), at install and after every deploy. The services can no longer write into the code; Python, finding it cannot save its cache, silently skips it and works from memory (start-up takes slightly longer, once per restart).

Alternatives considered:

- **`PYTHONDONTWRITEBYTECODE=1`**, a standard Python setting (the same as running `python -B`) that tells Python not to save caches. It works and is common in containers, but it only stops this one kind of write; the services could still write other things into the code. The first version of PR #27 used it.
- **`PYTHONPYCACHEPREFIX`**, a standard Python setting that redirects all caches to another folder (for example `/var/cache/lecture-bot/<course>`, which systemd can create for the service). It keeps the speed-up of caching; it could be added later if start-up time ever matters.
- **A separate environment owned by the service account.** Each deploy would then have to build that environment as `lecturebot`, needing more sudo rules, and there would be two environments to keep identical. More moving parts for no gain.

## Why we need it

When it is clear who may write where, a mistake or a compromised service can only damage what it owns, and deploys never trip over files another account created.

## Where it appears

- The ownership table in the runbook, `docs/deployment_ubuntu.md`, *Layout*.
- `publish-prod`'s permission reset, `scripts/publish_production.sh`.
- [[Concept-server-services]], [[Concept-course-instance]], [[Concept-code-checkout]].

## Sources

- [Python documentation: `PYTHONDONTWRITEBYTECODE`, `PYTHONPYCACHEPREFIX`](https://docs.python.org/3/using/cmdline.html#environment-variables).
- `man chmod` (permission modes), `man systemd.exec` (`User=`, `Group=`, `UMask=`).
