| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

A **tutor prompt** is the instructions the model follows in a session. Several things have to agree with it: the backend that calls the model, the pedagogy it is meant to carry out, and the lecture material it is given. A **contract** is a document that writes down one of those agreements, so each side can change without guessing what the other expects.

Two contracts exist today, and they do different jobs.

| | [Backend–Tutor Runtime Contract](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/backend_tutor_contract.md) | [Tutor Specification Contract](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/tutor_specification_contract.md) |
|---|---|---|
| **Between** | The backend and the prompt | The author of a tutor specification and the generator |
| **Says** | What a turn sends and returns, what the backend owns, what becomes state | Which sections a specification must have. It is [structural, not pedagogical](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/tutor_specification_contract.md#L5) |
| **Versioned?** | Yes: [0.6.1](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/backend_tutor_contract.md#L7) | No version that anything checks |
| **Who enforces it** | The code. A prompt [declares the version on its first line](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/prompts/pml_tutor_prompt.md#L1), and the backend [refuses a mismatch](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/app/prompt_loader.py#L67-L83) | The generator, a model following [its prompt](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/prompts/tutor_generator_prompt.md#L25), which reports failures |

## How they fit together

```
Tutor Specification Contract ─┐
Backend–Tutor Runtime Contract ┼─► prompt generator ─► tutor prompt + private-artifact schema
A tutor specification ────────┘
```

The [generator](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/prompts/tutor_generator_prompt.md#L1-L5) reads the three on the left. It checks the specification against both contracts and writes a prompt only if both checks pass. The admin archive then [links a prompt to everything that produced it](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/app/archive_helpers.py#L11-L17), so you can see its lineage.

**Status:** Statistics has a [specification](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/tutor_specification.md). PML's prompt is hand-written and has no specification yet; [scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39) would generate both courses' prompts.

## What neither contract covers

Neither says what is inside the lecture material. The backend contract only [names `rubric_text` and `lecture_context` as inputs](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/backend_tutor_contract.md#L50-L51), and the specification contract [leaves it to a specification](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/docs/tutor_specification_contract.md#L212) to say how inputs are used, if it wants to.

This did not matter while lecture-bot's own pipeline produced the material. It matters once local agents do ([scope issue #40](https://github.com/opherdonchin/lecture-bot/issues/40)), because they have to know what the prompt expects.

**[Scope issue #43](https://github.com/opherdonchin/lecture-bot/issues/43), approved, adds lecture package contracts for this ([PR #44](https://github.com/opherdonchin/lecture-bot/pull/44), not yet merged).** Each tutor prompt has its own. The prompt and the package each declare it, and `check-lecture` compares them. They are fulfilled because agents read them, and they describe the sort of information a tutor expects, not the content. [Concept-lecture-package](https://github.com/opherdonchin/lecture-bot/wiki/Concept-lecture-package) explains them.

## Why we need it

Contracts keep a generated or hand-written prompt from silently assuming something another part does not provide. The first-line declaration exists because prompts and code once drifted apart: see [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38).

## Where it appears

- [`app/prompt_loader.py`](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/app/prompt_loader.py): the declaration check.
- [`app/archive_helpers.py`](https://github.com/opherdonchin/lecture-bot/blob/367b789910a254a8bf050e5fb4988c19b0fb2c86/app/archive_helpers.py): the archive's links.
- Related: [[Concept-lecture-package]], [[Concept-tutor-json-replies]].

## Sources

- [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38): the versioned declaration.
- [Scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39): generating both prompts.
- [Scope issue #43](https://github.com/opherdonchin/lecture-bot/issues/43): the proposed third contract.
