| | |
|---|---|
| **Kind** | process |
| **Status** | understood |

## What this wiki is

This wiki is lecture-bot's **understanding map**: explanations of the code and the ideas it relies on, each marked with whether *you*, the researcher, currently understand it. It is never authoritative: the repository is the source, and a page that disagrees with the repository is wrong. The rules are in [HILD/process.md, *Understanding map*](https://github.com/opherdonchin/lecture-bot/blob/main/HILD/process.md#understanding-map); this page explains them for reading the wiki.

## Page kinds

A page's name starts with its kind.

| Kind | What it holds |
|---|---|
| `code` | One important module or script, as it is on `main`: what it does, how and why, how it fits, and what must stay true if it changes. It records the files it covers and the commit it describes. |
| `concept` | An idea the code relies on, such as [[Concept-reverse-proxy]]. |
| `process` | How we work and how the tooling works, such as this page. |
| `guide` | A reading path, such as [[Guide-scripts-and-tasks]]. |
| `resource` | A background source: what it is, a link, and why it matters here. |

## Statuses

Every page shows a **Status** in the table at its top. The [[Status-board]] lists all pages by status.

| Status | Who sets it | Meaning |
|---|---|---|
| `not-written` | nobody | No page exists yet; a page or pull request links to it. (Never shown on a page, since there is none.) |
| `stub` | agent | A placeholder, still to be written. |
| `draft` | agent | Written by the agent; you have not confirmed it. Every page starts here. |
| `understood` | **you only** | You have read it and it does its job. You can withdraw this at any time. |
| `needs-revision` | either | The page falls short (you read it and it didn't work, or the agent knows it's lacking). The agent owes a rewrite. |
| `needs-review` | either | You need to read it again: it was merged quickly, or you are no longer sure. |
| `stale` | script | The code the page describes has changed materially since the commit it records. |

`needs-revision` means *the page* must change; `needs-review` means *you* should read it again.

## How you change a status

- Edit the **Status** cell at the top of the page in the browser, for example from `draft` to `understood`, or
- tell the agent ("mark Concept-reverse-proxy understood", "this page didn't help"), and it records the change.

Only you can set `understood`. "I don't get it" is always a useful answer: it means the page needs work, and the agent sets it to `needs-revision`.

## How the map is kept current

- The agent drafts pages: concept pages before a review when you need them to follow a change, code pages after a merge.
- `HILD/scripts/wiki_status.py` marks code pages `stale` when their code changes and regenerates the [[Status-board]].
- The agent pulls the wiki before editing (to keep your browser edits) and pushes straight after.
