Welcome to the lecture-bot wiki!

This wiki is the **understanding map** for lecture-bot: explanations of the
code and the ideas it relies on, written for the researcher and marked with
whether the researcher has confirmed them. It is not authoritative; the
repository is. The rules for the map are in
[HILD/process.md](https://github.com/opherdonchin/lecture-bot/blob/main/HILD/process.md#understanding-map).

Each page starts with its **kind** and **status**; [[Process-understanding-map]] explains what they mean and how you change them. Only the researcher sets a
page to `understood`. See the [[Status-board]] for every page's status.

## Concepts

- [[Concept-server-services]]: services, systemd, template units, sudoers.
- [[Concept-reverse-proxy]]: ports, nginx and how browser paths reach the apps.
- [[Concept-deploying-with-git]]: commits, working tree, fast-forward deploys, rollback, tags.
- [[Concept-accounts-and-permissions]]: who owns, reads and writes what on the server, at install, run and update time.
- [[Concept-code-checkout]]: what a checkout is, and why the server's is only ever moved to reviewed versions.
- [[Concept-tutor-json-replies]]: how the tutor's replies are structured, and why some fail to parse.
- [[Concept-course-instance]]: one course's settings, data and services, sharing one code checkout.
- [[Concept-lecture-handshake]]: how an agent or instructor gets what's expected and installs a package, whatever the route.
- [[Concept-tutor-architecture]]: the backend, prompt and package, how they work together, and how they're kept in agreement.
- [[Concept-tutor-contracts]]: what a contract is, how contracts work, and who writes them.
- [[Concept-lecture-package]]: what a lecture package and a lecture brief are, who decides their contents, and how they reach a session.

## Process

- [[Process-understanding-map]]: page kinds, statuses, and how to change a status.

## Guides

- [[Guide-scripts-and-tasks]]: what each script and Pixi task does.

## Code

No code pages yet. They are written after a change merges and describe `main`.
