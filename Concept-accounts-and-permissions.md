| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

On a Linux server every file and folder has an **owner** (one account), a **group**, and three sets of permissions: what the owner may do, what members of the group may do, and what everyone else may do. Each set is some combination of **read**, **write**, and, for folders, **enter** (`x`). Permissions are often written as numbers: `7` = read+write+enter, `5` = read+enter, `6` = read+write, `4` = read, `0` = nothing. So a folder with mode `2755` lets its owner do everything (`7`), the group read and enter (`5`), and others read and enter (`5`). The leading `2` (*setgid*) makes new files inside inherit the folder's group.

A program runs **as** an account and can do exactly what that account may do. So the question "who may do what" is really "which account does each job, and what does that job need".

### Who does what

Lecture-bot on the server involves three kinds of actor:

- **You, the operator.** You install the server, deploy new versions, change a course's settings, add lecture packages, review sessions and make exports. So you need to **write the code** (a deploy replaces it), **write the settings**, and **read everything the courses produce**: databases, logs, exports. You do this when you log in by SSH, or when `publish-prod` logs in for you.
- **The services**, the student and admin apps of each course. They run all the time, unattended, and do what students and the admin page ask. So they need to **read the code** and their course's settings, and to **write their course's data**: the database, uploaded lectures, exports and logs. They never need to change the code, and they should not be able to: if a service misbehaves or is attacked, the damage stays inside its course's data.
- **The administrator (`root`)**, for the few things that affect the whole server: creating accounts and top-level folders, installing service definitions, configuring nginx, and granting the narrow permissions in the sudoers rules. You act as `root` only by running a single command with `sudo`, which asks for your password. A **sudoers rule** lets one account run one exact command as `root` without a password; lecture-bot has two per course (see [[Concept-server-services]]).

You and the services are different accounts, but each must reach some of the other's files: the services read the code you install, and you read the data the services write. A shared **group**, `appops`, connects them: both accounts are members, and folders are set so that the group can read, and, where the services work, write.

### The accounts

| Account | Represents | Needs to | Acts when |
|---|---|---|---|
| `opher` | you, the operator (**deployment user**) | write code and settings; read all course data and logs | you log in by SSH; `publish-prod` deploys |
| `lecturebot` | the services (a **service account**, which cannot log in) | read code and settings; write its courses' data and logs | always, while the apps run |
| `root` | the administrator | change system-wide configuration | you run a command with `sudo` |
| `appops` (a group, not an account) | both of the above | let each of them reach the other's files | always |

### Kinds of location

Files on the server fall into a few kinds, and who writes each kind follows from how often it changes and who changes it:

- **Code**, the [[Concept-code-checkout]] and its Python environment. It is the same for every course, changes only when you deploy, and can be rebuilt from GitHub at any time. So **you write it and the services only read it.**
- **Course data**: each course's database, lecture packages, Moodle files and exports. It changes all the time while students work, and it cannot be rebuilt, so it is backed up. So **the services write it**; you read it to review and export, and add lecture packages.
- **Course settings** (`instance.env`): ports, paths, the admin password and the OpenAI key. They change rarely and contain secrets. So **you write them**, the services may read them, and **nobody else** may read them.
- **Logs**: what the services print while running. **The services write them; you read them.**
- **System configuration**: service definitions, nginx and sudoers. It affects the whole server, so **only `root` changes it.**

### Who owns and writes what

| Location | Kind | Owner | Group (`appops`) may | Written by |
|---|---|---|---|---|
| `/srv/lecture-bot/code`, including `.pixi/` | code | `opher` | read | `opher` only, during setup and deploys |
| `/srv/lecture-bot/instances/<course>/` | course data | `lecturebot` | read and write | the services while running; you, for lecture packages and exports |
| `…/instances/<course>/instance.env` | course settings | `opher` | read (mode `0640`; others nothing) | you; systemd reads it when starting the services |
| `/var/log/lecture-bot/` | logs | `lecturebot` | read | the services |
| `/etc/systemd/system/lecture-bot@*.service`, `/etc/nginx/…`, `/etc/sudoers.d/…` | system configuration | `root` | — | you, with `sudo` |

### When each account acts

- **Install** (runbook Parts 1–2): with `sudo`, you create the accounts, the top-level folders `/srv/lecture-bot` and `instances/`, and each course folder (owned by `lecturebot`), and you install the service definitions, nginx and sudoers rules. As yourself, you clone the repository into `code/`, build the Python environment and write each `instance.env`.
- **Running:** systemd starts each course's two services as `lecturebot`. They read the code and the environment (allowed: the group may read), read their settings, and read and write only their own course folder and logs.
- **Updating** (`publish-prod`): as you, over SSH, git moves the checkout to the new version and Pixi installs exactly what `pixi.lock` lists. The script then resets the code's permissions to *the group may read, not write*, and restarts the services through your sudoers rule.

## Why we need it

When it is clear who may write where, a mistake or a compromised service can only damage what it owns, and deploys never trip over files another account created.

## Where it appears

- The ownership table in the runbook, `docs/deployment_ubuntu.md`, *Layout*.
- `publish-prod`'s permission reset, `scripts/publish_production.sh`, introduced by [PR #27](https://github.com/opherdonchin/lecture-bot/pull/27) after the services were found writing into the code.
- [[Concept-server-services]], [[Concept-course-instance]], [[Concept-code-checkout]].

## Sources

- [Python documentation: `PYTHONDONTWRITEBYTECODE`, `PYTHONPYCACHEPREFIX`](https://docs.python.org/3/using/cmdline.html#environment-variables).
- `man chmod` (permission modes), `man systemd.exec` (`User=`, `Group=`, `UMask=`).
