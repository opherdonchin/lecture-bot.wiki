| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

The **lecture package handshake** is the fixed exchange between whoever prepares a lecture and the course's instance (see [[Concept-course-instance]]): ask what's expected, send a package, get a result. Its point is that this exchange stays the same as the way of reaching an instance improves. [The handshake document](https://github.com/opherdonchin/lecture-bot/blob/9722e9b7c414004112b397501c49e546e0f39e59/docs/lecture_package_handshake.md) is the authority ([PR #47](https://github.com/opherdonchin/lecture-bot/pull/47), not yet merged).

Think of it as three questions an agent can ask:

| Operation | The question | What comes back |
|---|---|---|
| `contract` | What does this course's tutor need? | The contract, the shared rules and the instructions |
| `check` | Would this package be accepted? | A result. Nothing is installed |
| `install` | Please install this package | A result. The lecture is installed switched off |

A **package** travels as a `.zip` with its files at the top level. A **result** is the same JSON whichever route asked.

## Why we need it

Before this, an agent had to work inside a lecture-bot clone, and the install command had to know the server's folders. A course like QNM, whose agent works in its own repository, could not have used it. Now such an agent needs only its course's materials and a way to reach the instance.

## What changes later, and what does not

| | Now | With admin hooks later |
|---|---|---|
| Operations, archive, result | The same | The same |
| An agent's route | A command over SSH | A web request |
| An agent's credential | Its SSH access | A token limited to these operations |
| By hand | The admin page | The admin page |

All routes call one module, so they cannot drift apart.

## How the pieces fit, for a new course

Take a new course, QNM:

1. **Lecture-bot holds** QNM's tutor prompt and its [package contract](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contract.md). The prompt declares the contract (see [[Concept-tutor-contracts]]).
2. **QNM's repository holds** a recipe and one line in `AGENTS.md` saying how to reach the instance. The recipe is entirely local to the course: where its sources are and what it emphasises.
3. **An agent in QNM's repository** runs `contract`, gets the contract and its instructions, reads the recipe, builds the package, and runs `check`.
4. **The instructor reviews** the brief. Nothing but that review checks content (see [[Concept-lecture-package]]).
5. **The agent runs `install`** when asked, and the instructor switches the lecture on in the admin page.

An agent that cannot reach the instance, such as one on GitHub, stops after building and hands over the package.

## Pitfalls

- **The handshake has to be deployed.** The command runs from the server's code, so a change does not exist for agents until it is deployed. In return, the contract an agent receives is the one the live prompt declares.
- **`ok` does not mean good.** It means the package loads and declares the right contract.
- **One fixed path remains until hooks exist:** the command's location on the server, in a line of a course's `AGENTS.md`.

## Where it appears

- [`app/lecture_packages.py`](https://github.com/opherdonchin/lecture-bot/blob/9722e9b7c414004112b397501c49e546e0f39e59/app/lecture_packages.py): the one module all routes call.
- [`scripts/lecture-package`](https://github.com/opherdonchin/lecture-bot/blob/9722e9b7c414004112b397501c49e546e0f39e59/scripts/lecture-package): the command on the server.
- The admin app's *Lecture Packages* page ([PR #48](https://github.com/opherdonchin/lecture-bot/pull/48), not yet merged).

## Sources

- [Scope issue #46](https://github.com/opherdonchin/lecture-bot/issues/46), [PR #47](https://github.com/opherdonchin/lecture-bot/pull/47), [PR #48](https://github.com/opherdonchin/lecture-bot/pull/48), and [decision 0003](https://github.com/opherdonchin/lecture-bot/blob/c29b05561a792c19b18865d3ffc9fc6fbb73f5c6/HILD/decisions/0003-lecture-package-handshake.md) ([PR #49](https://github.com/opherdonchin/lecture-bot/pull/49)).
