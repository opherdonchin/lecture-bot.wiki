| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |

## The idea

A **contract** is a written agreement between two parts of the system that change separately. It says what each may expect of the other, so that either can change without having to read the other's internals.

What the parts are, and how they work together, is on [[Concept-tutor-architecture]]. This page is about contracts themselves: how they work and who writes them.

## What a contract consists of

- **Two sides:** who relies on it, and who supplies it.
- **What's agreed:** only what one side actually relies on. A requirement nobody uses doesn't belong in it.
- **An identity,** where a version matters: a version number or a versioned name.
- **A declaration,** where it can be checked: each side says which contract it was written for.
- **A response to a mismatch,** chosen for what a mismatch would cost.

## How contracts work

**1. Declaring.** A prompt names its contracts on its first lines, and the backend removes those lines before the model sees them:

```text
Backend contract: 0.6.1

Lecture package contract: pml-brief-1
```

**2. Comparing.** A declaration lets a program spot a mismatch without understanding the content. It shows that two parts claim the same agreement, not that either one keeps it.

**3. Reading.** Some of a contract can't be checked by a program. Whoever writes a prompt or package reads the contract and follows it, and a review confirms that. A declaration can't stand in for this.

**4. Responding to a mismatch.** How strict to be depends on the damage:

| A mismatch would mean | So | Example |
|---|---|---|
| Every turn breaks | Refuse while running | Backend contract |
| A poorer tutor, not a broken one | Refuse when preparing, not while running, since refusing could take a live lecture down | Lecture package contract |

**5. Changing.** A contract and whatever relies on it change in the same pull request, with a new version. Older parts aren't kept working by default: a course that isn't ready stays on its pinned code ([`AGENTS.md`, rule 5](https://github.com/opherdonchin/lecture-bot/blob/7835292d5e6eae3ca214ab77a2dd20b1af345737/AGENTS.md#L56-L60)). So a new version means a real change, not an option.

**6. Invalidating.** Some changes always make a contract out of date, and others only might:

| A change to | Backend contract | Lecture package contract |
|---|---|---|
| The backend | Invalidates it | |
| What packages actually supply, in the sorts of information rather than one lecture's content | | Invalidates it |
| A tutor specification | May invalidate it | May invalidate it |
| The prompt generator | May invalidate it, if it changes how contracts are specified or what's required of them | Same |

Code can't detect the "may" cases, so [every pull request explanation states whether it violates or invalidates a contract](https://github.com/opherdonchin/lecture-bot/blob/7835292d5e6eae3ca214ab77a2dd20b1af345737/HILD/process.md#presentations). The contracts themselves hold the rule: [backend](https://github.com/opherdonchin/lecture-bot/blob/7835292d5e6eae3ca214ab77a2dd20b1af345737/docs/backend_tutor_contract.md#L9), [lecture package](https://github.com/opherdonchin/lecture-bot/blob/7835292d5e6eae3ca214ab77a2dd20b1af345737/docs/lecture_package_contract.md#L71).

## Who writes them

**The agent drafts and the researcher accepts,** through a reviewed pull request, as with any change. What differs is what drives the change:

| Contract | Changes when | Who decides the content |
|---|---|---|
| Backend contract | The backend's interface changes | Whoever changes the code; the code states the version it implements, and the two have to agree |
| Specification contract | We change what a specification must settle | The researcher |
| Lecture package contract | Its prompt starts or stops relying on some kind of information | The researcher, accepting it with the prompt that uses it |

Authors of specifications, prompts and packages are **readers** of a contract, not writers. A preparing agent that needs something a contract doesn't list doesn't work around it; the contract changes first.

A contract doesn't cover everything about its subject. Lecture content, and a course's sources and emphases, stay [outside the package contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contract.md).

## The contracts we have

| Contract | In short | Version | Its role |
|---|---|---|---|
| [Backend–Tutor Runtime Contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/backend_tutor_contract.md) | What a turn sends and returns, and who owns what | [0.6.1](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/backend_tutor_contract.md#L7) | [Backend and prompt](Concept-tutor-architecture#the-three-parts-at-run-time) |
| [Lecture package contracts](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contract.md), one per prompt | The sorts of information a prompt expects about a lecture | Versioned name, such as [`pml-brief-1`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/lecture_package_contracts/pml-brief-1.md) | [Prompt and package](Concept-tutor-architecture#the-three-parts-at-run-time) |
| [Tutor Specification Contract](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/tutor_specification_contract.md) | What a tutor specification must contain. It's [structural, not pedagogical](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/docs/tutor_specification_contract.md#L5) | None that anything checks | [Input to the generator](Concept-tutor-architecture#where-the-parts-come-from) |

**Is a separate package contract fundamental? No.** [Decision 0002](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/HILD/decisions/0002-lecture-package-contract.md) made it separate, for practical reasons, and that stands. What a tutor expects of its lecture material could also reasonably sit in its specification, since both describe one tutor. The researcher [flagged this on 2026-10-31](https://github.com/opherdonchin/lecture-bot/issues/39#user-content-rests-on) and regards the separation as an implementation choice, not a design principle, so it shouldn't be used as a reason for other design choices.

## Why we need it

Written agreements keep a prompt from silently assuming something another part doesn't provide. The backend's declaration exists because [prompts and code once drifted apart](https://github.com/opherdonchin/lecture-bot/pull/38). Package contracts became necessary when [local agents began preparing lecture material](https://github.com/opherdonchin/lecture-bot/issues/40) and needed to know what a prompt expects.

## Where it appears

- [`app/prompt_loader.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/app/prompt_loader.py): reading the declarations and refusing a mismatch.
- [`scripts/lecture_package.py`](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/scripts/lecture_package.py): comparing a package with its prompt.
- Related: [[Concept-tutor-architecture]], [[Concept-lecture-package]], [[Concept-lecture-handshake]].

## Sources

- [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38): the versioned declaration.
- [Decision 0002](https://github.com/opherdonchin/lecture-bot/blob/e04d2bf7049c3c24ce9f003e3cabaeb72770017b/HILD/decisions/0002-lecture-package-contract.md) and [PR #44](https://github.com/opherdonchin/lecture-bot/pull/44): lecture package contracts.
- [PR #50](https://github.com/opherdonchin/lecture-bot/pull/50): makes the package contract required by generation and activation.
- [PR #52](https://github.com/opherdonchin/lecture-bot/pull/52): the rules on backward compatibility and on stating a change's effect on contracts.
