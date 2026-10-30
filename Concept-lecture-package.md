| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

A **lecture package** is the folder that tells the tutor everything it knows about one lecture. It is what a course instance (see [[Concept-course-instance]]) keeps in its `lectures/` folder, one folder per lecture. It is not in the repository, because it holds private course material.

## Who decides what a package contains

Five different things decide this, at different levels. Keeping them apart answers most questions about packages. Each tutor prompt has its own [lecture package contract](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contracts/), and the [shared document](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contract.md) holds what they have in common ([PR #44](https://github.com/opherdonchin/lecture-bot/pull/44), not yet merged).

| Level | What it settles | Who decides | Required, or an example? |
|---|---|---|---|
| **1. [The app](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contract.md#1-what-the-app-requires-of-every-package)** | What every package needs in order to run, **whatever the contract** | The code | **Required.** Exact |
| **2. [Rules for a contract](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contract.md#2-what-makes-a-contract-valid)** | What makes any contract valid | The researcher, by accepting the shared document | **Required** of every contract |
| **3. [A contract](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contracts/pml-brief-1.md)**, such as `pml-brief-1` | The **sorts of information** one tutor prompt expects about a lecture | The researcher, accepting it together with the prompt | The sorts of information are expected. Their wording and layout are **examples**, except for a few named exact items |
| **4. A course's recipe** | Where that course's sources are, and what it emphasises | The researcher, who owns it | The course's own choices. It can add to a contract, not subtract from it |
| **5. The lecture's content** | Its topics, what is taught, how it is scored | The agent proposes; the researcher reviews | Nothing checks this but the review |

**Level 1: what every package needs, whatever the contract.**

- `lecture_config.json`, valid JSON, and `rubric.md`.
- Any context file the course's `lectures/config.json` marks required. Statistics lists slides, handout, minutes and optional bot notes; PML lists only bot notes.
- Topic headings in `rubric.md`. The app would still open a session without them, but it keeps scores only for known topics, so nothing could be scored.

Those headings are the only text inside a package that the code reads.

**Level 2: what makes a contract valid.** It has a versioned name. A prompt declares it. It fits level 1. It lists only what the prompt or the backend uses. It describes sorts of information, not content. And it changes with its prompt.

**Level 3: a contract.** For PML, this is what the tutor expects to know about the lecture and each topic: what was taught versus intended, the derivation steps, what counts as strong evidence, and so on. The [contract's example layout](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/docs/lecture_package_contracts/pml-brief-1.md#an-example-layout) is what L01 and L02 use. Another layout supplying the same information is equally valid.

**How a contract and a recipe differ.** The contract says what the tutor needs, and does not depend on where it comes from. The recipe says how to get it from this course's materials: which files, in which repository, with what emphasis. A contract belongs to a prompt, and a recipe belongs to a course. An agent reads both.

**The code does not judge content.** A package with well-formed headings and poor content passes every check, and the tutor will use it. The researcher's review is the only check on content, which the researcher has accepted ([decision 0002](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/HILD/decisions/0002-lecture-package-contract.md)).

## How a brief becomes a session

1. **A student opens the lecture.** The app [refuses a lecture whose `active` is false](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/main.py#L111-L112) and [does not list it](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/main.py#L75-L83). A missing `active` counts as on.
2. **The app works out the topics** with [`resolve_topic_defs`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L212-L216): the config's `topics` list if there is one, otherwise the brief's headings.
3. **It picks topics for this session** [at random](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L431-L436), up to the instance's `SAMPLED_TOPIC_COUNT` ([7 in PML's example settings](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/deploy/instances/pml.env.example#L48)). A brief with more topics than that loses some, at random, in each session.
4. **The whole brief goes into the tutor's prompt** as [`rubric_text`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L534), on every turn. That is the tutor's only knowledge of the lecture, apart from the context files.
5. **The tutor scores each topic by its ID.** The grade then [takes the student's best four topics](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/docs/grading_policy.md#L45-L47), [whichever they are](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/docs/grading_policy.md#L116).

## The marks inside a brief

Some text in a brief is read by the code or the prompt; the rest only needs to say the right thing.

- **Topic headings** (level 1, exact): `### T<n>. <name>`, or `### T<n> — <name>`. [`parse_rubric_topics`](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/app/bot_engine.py#L412-L428) reads each topic's ID and name from them. Students see the names as starting choices.
- **`- **Load-bearing:**`** (level 3, a convenience): it names the topics the lecture exists to build, and [`check-lecture`](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/scripts/lecture_package.py#L60-L115) shows the line to the researcher to confirm. Without it the check reports none marked and still passes. [The PML prompt tells the tutor to prefer those topics](https://github.com/opherdonchin/lecture-bot/blob/7e0a86ef2aa352445b8d81056514d4b6bbb2dfd8/prompts/pml_tutor_prompt.md#L40), but nothing guarantees a session reaches them.
- **`#### Teach`, `#### Assess`, `**Strong:**` and so on** (level 3, examples): nothing reads these as text. They are one way of laying out the information.
- **`Importance`** (no longer used): `core`, `important` or `brief` under a heading. The app parses it if it is there and then uses it for nothing, and the PML prompt does not mention it. The contract drops it, and L01's brief still has it, harmlessly.

## Why a topic list can be in the config

The `topics` list in `lecture_config.json` is a **copy** of the brief's headings, not a separate decision. The Statistics pipeline writes it: the [admin upload](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/admin_workflow.py#L228-L239) and the [build script](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/scripts/build_lecture_package.py#L245-L270). The agent that built PML's L01 did the same.

Because the app prefers the copy, editing a brief without updating the copy leaves sessions running on the old topics, with no error. That is why `check-lecture` rejects a list that disagrees with the brief, and why the contract says not to write one.

## Where the files are

- **On the server:** `/srv/lecture-bot/instances/<course>/lectures/`. This location is set in each instance's settings ([PML's](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/deploy/instances/pml.env.example#L18)) and explained in [[Concept-course-instance]]. Who may read and write it is in [[Concept-accounts-and-permissions]].
- **On the researcher's machine:** `~/lecture-bot-instances/<course>/`. This is an ordinary folder, outside the clone because of [`AGENTS.md` rule 2](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/AGENTS.md#L43). An agent created it on 2026-10-21 at the researcher's request, to hold a copy of the Statistics server data ([journal](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/HILD/journal/2026-10-21.md#L19)). It is not in Git, so nothing in it has a history.
  - `lectures/` holds the packages.
  - `build/` holds an agent's working files: converted sources and a provenance note.
  - `lecture_recipe.md` is the course's recipe.

  Only `lectures/` mirrors the server. `build/` and the recipe come from [scope issue #40](https://github.com/opherdonchin/lecture-bot/issues/40), which is their only specification.

## How a package reaches students

There are two routes.

- **Statistics: the admin pipeline.** The researcher uploads sources to the admin page, which builds the package. See the [README's *Lecture Packages*](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/README.md#L167).
- **PML: an agent, proposed in [PR #41](https://github.com/opherdonchin/lecture-bot/pull/41).** The agent reads the contract its course's prompt declares, follows the recipe and builds the package locally. `check-lecture` loads it with the student app's own loader and compares the declared contract with the prompt's. `push-lecture` then copies only the files the app reads to the server, always switched off.

On either route, a lecture is switched on by the "active" box on its [admin page](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/admin_main.py#L786-L798). Students can see it as soon as that is saved.

## Why we need it

The package separates what changes every lecture from the code, which does not. It also keeps private course material out of the public repository, and lets each course prepare its lectures differently while the student app stays the same.

## Where it appears

- [`app/lecture_loader.py`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/lecture_loader.py): the loader.
- [`example_content/`](https://github.com/opherdonchin/lecture-bot/tree/40eea206f12a07a5b72c5b0a21810c85f16dccce/example_content): a public example package.
- Related: [[Concept-tutor-contracts]], [[Concept-course-instance]], [[Concept-accounts-and-permissions]], [[Guide-scripts-and-tasks]].

## Sources

- [Scope issue #17](https://github.com/opherdonchin/lecture-bot/issues/17): the hand-built L01 package.
- [Scope issue #31](https://github.com/opherdonchin/lecture-bot/issues/31), [PR #32](https://github.com/opherdonchin/lecture-bot/pull/32), [PR #37](https://github.com/opherdonchin/lecture-bot/pull/37): the PML tutor and the brief format. PR #32 proposed a page on the lecture brief; this page covers it.
- [PR #34](https://github.com/opherdonchin/lecture-bot/pull/34): hiding inactive lectures.
- [Scope issue #40](https://github.com/opherdonchin/lecture-bot/issues/40), [PR #41](https://github.com/opherdonchin/lecture-bot/pull/41): agent-prepared lectures.
