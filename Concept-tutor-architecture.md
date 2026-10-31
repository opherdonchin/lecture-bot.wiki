| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-revision |

## The idea

A **tutor** is three parts working together at run time:

- **The backend:** lecture-bot's code. It runs the session, calls the model, and owns state, grades and timing.
- **The prompt:** the instructions the model follows, which give the tutor its teaching behaviour.
- **The package:** one lecture's material, which gives the tutor something to teach.

Each pair can change separately, so each pair needs a written agreement on what it can expect of the other. Those agreements are **contracts**. This page is about the parts and how they're kept in agreement; [[Concept-tutor-contracts]] is about contracts as such.

## The three parts at run time

```mermaid
flowchart LR
    PKG["<b>Package</b><br/>rubric.md, context files,<br/>lecture_config.json"]
    BE["<b>Backend</b><br/>sessions, state,<br/>grades, timing"]
    PR["<b>Prompt</b><br/>teaching behaviour"]
    M(["Model"])

    PKG -- "files the app requires" --> BE
    BE -- "fills in the prompt:<br/>rubric_text, lecture_context, state, timing" --> PR
    PR -- "system prompt" --> M
    M -- "tagged reply" --> BE
    PR -. "backend contract" .- BE
    PR -. "package contract" .- PKG
```

Solid arrows are what flows on a turn. Dotted lines are the contracts.

| Pair | What each expects | Written down in |
|---|---|---|
| Backend and prompt | The backend supplies the runtime inputs. The prompt returns a tagged reply and updates only the fields it may | [Backend contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/backend_tutor_contract.md) |
| Prompt and package | The package supplies the sorts of information this prompt relies on | The prompt's lecture package contract, such as [`pml-brief-1`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contracts/pml-brief-1.md) |
| Backend and package | The files, settings and topic headings the app needs to run | [Lecture package contracts, §1](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contract.md#1-what-the-app-requires-of-every-package). This one is a description of the code, not a versioned contract |

**The backend carries the package to the prompt without reading it.** Beyond the [topic headings](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/bot_engine.py#L412), it doesn't look inside the material. So only the prompt and the package know what the brief's content means, and that's why they need their own contract.

## One turn

```mermaid
sequenceDiagram
    participant S as Student
    participant B as Backend
    participant M as Model
    S->>B: message
    B->>B: refuse if the prompt declares another backend contract
    B->>M: prompt filled with package, state and timing, plus recent messages
    M->>B: tagged reply
    B->>B: parse the reply, then clean the state update
    B->>B: check the private note, one repair attempt if it's invalid
    B->>S: the message, or a fallback reply
```

## Where the parts come from

Each part is prepared separately, by different people or agents, which is why the agreements have to be written down.

```mermaid
flowchart TD
    SPEC["Tutor specification"] --> GEN
    SC["Specification contract"] --> GEN
    BC["Backend contract"] --> GEN
    PC["Package contract"] -. "PR 50 adds this" .-> GEN
    GEN["Generator"] --> PROMPT["Prompt and private-note schema"]
    PROMPT --> ACT{"Activation<br/>in the archive"}
    PC --> AG
    REC["Course recipe and sources"] --> AG["Preparing agent"]
    AG --> PACK["Package"]
    PACK --> CHK{"Package check"}
    ACT --> RUN["Tutor at run time"]
    CHK --> RUN
    CODE["Backend code"] --> RUN
```

**Today this is partly aspirational.** PML's prompt is hand-written, and on `main` the generator is out of date. [PR #50](https://github.com/opherdonchin/lecture-bot/pull/50), not merged, updates it, and [scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39) then generates PML's prompt. Statistics is pinned to `v0.6.0`, and [issue #51](https://github.com/opherdonchin/lecture-bot/issues/51), a proposed scope, lists what it must catch up with.

## How the agreements are kept

Every check happens at a particular moment, and it does what suits the cost of a mismatch at that moment.

| Moment | What's checked | By what | If it fails |
|---|---|---|---|
| Writing a prompt | The specification fits the contracts | [The generator](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/prompts/tutor_generator_prompt.md), a model | It reports the problem and writes no prompt. This rests on the model's judgment |
| Activating a prompt | It has all its links, to the active contracts | [`is_activatable`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/archive_helpers.py#L92) | Not activated. [PR #50](https://github.com/opherdonchin/lecture-bot/pull/50) adds the required package contract, the contract's version, and the prompt's own lines |
| Preparing a package | Its declared contract matches its prompt's, its headings are well formed | [`check_lecture`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/scripts/lecture_package.py#L67) | The check fails. Lectures already installed aren't affected |
| Opening a lecture | Required files exist | [`load_lecture_package`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/lecture_loader.py#L44-L60) | The lecture can't be loaded |
| Starting a session and each student message | The prompt declares the backend contract the code implements | [`_refuse_unusable_tutor_prompt`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/main.py#L521-L526) | HTTP 503, with a message to tell the course staff |
| Each model reply | The reply can be parsed | [`parse_tagged_reply`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/bot_engine.py#L275) | Fallback reply; see [[Concept-tutor-json-replies]] |
| Each model reply | The state update stays within what the tutor may change | [`sanitize_state_update`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/bot_engine.py#L769) | Disallowed fields and unknown topics are dropped |
| Each model reply | The private note fits its schema | [`validate_private_artifact`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/main.py#L255-L276) | One repair attempt, then a fallback, logged |

**What nothing checks by machine:**

- whether a package's content is any good, which rests on the researcher's review ([decision 0002](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/HILD/decisions/0002-lecture-package-contract.md));
- whether a prompt really does what its specification says, or relies only on what its package contract lists, which rests on review of the PR changing them;
- the package and prompt declarations while a session runs. A mismatch there makes a poorer tutor, not a broken one, and refusing could take a live lecture down.

## Why we need it

Each part changes for its own reasons: code with releases, the prompt with teaching decisions, packages with every lecture. Without clear boundaries, any one of those changes could silently break a tutor. This happened with prompts and code before the [versioned declaration of PR #38](https://github.com/opherdonchin/lecture-bot/pull/38).

## Where it appears

- [`app/main.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/main.py) and [`app/bot_engine.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/bot_engine.py): the turn.
- [`app/lecture_loader.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/lecture_loader.py) and [`scripts/lecture_package.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/scripts/lecture_package.py): the package side.
- [`app/archive_helpers.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/archive_helpers.py) and [`app/admin_generation.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/admin_generation.py): the prompt's lineage.
- Related: [[Concept-tutor-contracts]], [[Concept-lecture-package]], [[Concept-lecture-handshake]], [[Concept-tutor-json-replies]], [[Concept-course-instance]].

## Sources

- [Backend contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/backend_tutor_contract.md), [lecture package contracts](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contract.md) and [specification contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/tutor_specification_contract.md).
- [Decision 0002](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/HILD/decisions/0002-lecture-package-contract.md).
