| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

**Deploying** means making the server run a new version of the code.

Some git vocabulary first:

- A **repository** is the project together with its full history. GitHub
  holds the shared copy; your laptop and the server each have their own copy,
  called a **clone** or **checkout**.
- A **commit** is one saved version of the whole project, identified by a
  short code such as `3f4979a`.
- `main` is the branch holding the accepted history. Under HILD, code reaches
  `main` only when you merge a reviewed pull request.
- The **working tree** is the set of ordinary files you see in a checkout's
  folder. It is normally identical to some commit, but anyone can edit the
  files, so it may differ. Files that git does not track, such as lecture
  folders and databases, also sit in the working tree, and git leaves them
  alone.

**The old way: copy files.** The previous `publish-prod` used `rsync` to make
the server's folder an exact copy of the folder on your laptop, deleting
whatever the laptop lacked. The server then ran whatever your laptop had,
reviewed or not. Because `lectures/` was not excluded, the server's newer
lectures would have been deleted.

**The new way: move the server's checkout to a commit.** The server already
has a git checkout of the code. To deploy, the script connects to the server
and tells git there to move forward to the newest commit on GitHub's `main`.
This is a **fast-forward**: only possible when the server's current commit is
an ancestor of the new one, so nothing on the server is discarded. Git
changes only the files it tracks; lectures, the database and the server's
own documents are untouched.

Before moving, the script refuses to run if:

- someone has edited tracked files on the server (their work would be lost);
- the server's checkout is not on `main`.

**Rollback** is going back to an earlier commit: the script prints the
previous commit before each deploy, and
`pixi run publish-prod -- --revision <commit>` returns the server to it.

**Tags** are human-readable names attached to commits, marking releases:
`v0.2` is the first deployment and `v0.3.0` what Statistics ran at the end
of the 2026 spring semester. `--revision v0.3.0` deploys or rolls back to a
tag. How releases are scoped and tagged is proposed in
[scope issue #20](https://github.com/opherdonchin/lecture-bot/issues/20).

## Why we need it

Production should run reviewed code and nothing else, should be easy to
update with one command, and should be easy to undo. A git-based deploy
gives all three; copying files from a laptop gives none of them reliably.

## Where it appears

- The deploy script: `scripts/publish_production.sh`, run as
  `pixi run publish-prod` (see [[Guide-scripts-and-tasks]]).
- Runbook Part 3, `docs/deployment_ubuntu.md`.
- The services restarted after a deploy: [[Concept-server-services]].

## Sources

- [Pro Git, chapter 3.2: basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) (fast-forward).
- [Pro Git, chapter 2.6: tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging).
