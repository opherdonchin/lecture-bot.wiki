| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

A **tutor prompt** is the instructions the model follows in a session. Several things have to agree with it: the backend that calls the model, the pedagogy it is meant to carry out, and the lecture material it is given. A **contract** is a document that writes down one of those agreements, so each side can change without guessing what the other expects.

Three kinds of contract exist today, and they do different jobs.

| | [Backend–Tutor Runtime Contract](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md) | [Tutor Specification Contract](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/tutor_specification_contract.md) | [Lecture package contracts](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contract.md) |
|---|---|---|---|
| **Between** | The backend and the prompt | The author of a tutor specification and the generator | The prompt and whoever prepares a lecture package |
| **Says** | What a turn sends and returns, what the backend owns, what becomes state | Which sections a specification must have. It is [structural, not pedagogical](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/tutor_specification_contract.md#L5) | The sorts of information a prompt expects about a lecture, not the content. Each prompt has its own, such as [`pml-brief-1`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contracts/pml-brief-1.md) |
| **Versioned?** | Yes: [0.6.1](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md#L7) | No version that anything checks | Yes: the [name ends in a version](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contract.md#2-what-makes-a-contract-valid) |
| **Who enforces it** | The code. A prompt [declares the version on its first line](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/prompts/pml_tutor_prompt.md#L1), and the backend [refuses a mismatch](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/prompt_loader.py#L78-L94) | The generator, a model following [its prompt](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/prompts/tutor_generator_prompt.md#L25), which reports failures | Partly. The prompt [declares it](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/prompts/pml_tutor_prompt.md#L3) and the package declares it, and [`check-lecture` compares them](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/scripts/lecture_package.py#L124-L151) when a lecture is prepared. Otherwise it is [fulfilled by being read](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contract.md#L11) |

**Why refusing differs.** A backend contract mismatch breaks every turn, so the backend refuses it. A package contract mismatch makes a poorer tutor, and refusing while running could take a live lecture down, so [the backend doesn't compare them](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contract.md#L72).

## How they fit together

On `main`, the generator reads two contracts and a specification:

```
Tutor Specification Contract ─┐
Backend–Tutor Runtime Contract ┼─► prompt generator ─► tutor prompt + private-artifact schema
A tutor specification ────────┘
```

The [generator](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/prompts/tutor_generator_prompt.md#L1-L7) checks the specification against both contracts and writes a prompt only if both checks pass. The admin archive then [links a prompt to everything that produced it](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/archive_helpers.py#L11-L17), so you can see its lineage.

**The generator does not read lecture package contracts yet, and is out of date.** On `main` it still asks for JSON-only replies. [PR #50](https://github.com/opherdonchin/lecture-bot/pull/50), not merged, would update it for contract 0.6.1 and make the lecture package contract a generator input and an archive link, when a course has one. Until then, [`pml-brief-1`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/lecture_package_contracts/pml-brief-1.md) and PML's hand-written prompt are kept in step by hand.

**Status:** Statistics has a [specification](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/tutor_specification.md) and [no lecture package contract](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/HILD/decisions/0002-lecture-package-contract.md). PML's prompt is hand-written and has no specification yet. [Scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39) would generate both courses' prompts.

## Is a separate package contract fundamental?

No. [Decision 0002](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/HILD/decisions/0002-lecture-package-contract.md) made it a separate contract: a change to the backend contract would force every prompt and the production code to move together, and the specification contract tells someone how to write a specification, not what to put in a package.

It would also be reasonable to put what a tutor expects of its lecture material in the tutor specification, since both describe one tutor. The researcher [flagged this on 2026-10-31](https://github.com/opherdonchin/lecture-bot/issues/39#user-content-rests-on) and regards the separation as an implementation choice, not a design principle. The decision stands, but it shouldn't be treated as a reason on its own for other design choices.

## Why we need it

Contracts keep a generated or hand-written prompt from silently assuming something another part does not provide. The first-line declaration exists because prompts and code once drifted apart: see [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38). Package contracts became necessary once local agents, not lecture-bot's own pipeline, prepared lecture material ([scope issue #40](https://github.com/opherdonchin/lecture-bot/issues/40)), because those agents have to know what the prompt expects.

## Where it appears

- [`app/prompt_loader.py`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/prompt_loader.py): the declarations and the backend contract check.
- [`scripts/lecture_package.py`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/scripts/lecture_package.py): the package check. [PR #47](https://github.com/opherdonchin/lecture-bot/pull/47), not merged, would move it into the lecture package handshake.
- [`app/archive_helpers.py`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/archive_helpers.py): the archive's links.
- Related: [[Concept-lecture-package]], [[Concept-lecture-handshake]], [[Concept-tutor-json-replies]].

## Sources

- [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38): the versioned declaration.
- [Decision 0002](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/HILD/decisions/0002-lecture-package-contract.md) and [PR #44](https://github.com/opherdonchin/lecture-bot/pull/44): lecture package contracts.
- [Scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39): generating both prompts.
- [Scope issue #43](https://github.com/opherdonchin/lecture-bot/issues/43): adding the package contracts.
