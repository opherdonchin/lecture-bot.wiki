| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

A **lecture package** is the folder of files that tells the tutor everything it knows about one lecture. It is what a course instance (see [[Concept-course-instance]]) keeps in its `lectures/` folder, one folder per lecture, and it is not in the repository because it holds private course material.

The student app needs only:

| File | What it does |
|---|---|
| `lecture_config.json` | Title, course, whether students can see the lecture (`active`), and optionally a copy of the topic list. |
| `rubric.md` | Topics and scoring guidance. For PML this file is a **lecture brief**: one document that replaces both the rubric and the separate lecture context. |
| Context files | Whatever the course's `lectures/config.json` lists. Statistics lists slides, handout and minutes; PML lists only the instructor's `bot_notes.md`. |

Other files in the folder, such as a transcript or a notebook, are never read by the tutor.

## Who decides what a package contains

Four layers decide this, and only the first is enforced in full.

| Layer | What it decides | Where it is written | Who decided | What enforces it |
|---|---|---|---|---|
| Code | Which files must exist | [`load_lecture_package`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/lecture_loader.py#L44-L99) | Lecture-bot's code | The student app, when it loads a lecture |
| [Lecture package contract](https://github.com/opherdonchin/lecture-bot/blob/fa32a6cdfeec8018b4ddaf21b7c6d11e0e09cbc5/docs/lecture_package_contract.md) | The sort of information a tutor expects about a lecture (proposed in [PR #44](https://github.com/opherdonchin/lecture-bot/pull/44), not yet merged) | `docs/lecture_package_contract.md`, which replaces the earlier brief format document | Drafted by agents ([PR #32](https://github.com/opherdonchin/lecture-bot/pull/32), [PR #37](https://github.com/opherdonchin/lecture-bot/pull/37), [PR #44](https://github.com/opherdonchin/lecture-bot/pull/44)); the researcher approved its design in [scope issue #43](https://github.com/opherdonchin/lecture-bot/issues/43) | Agents read it when preparing a prompt or a package. `check-lecture` compares the format each one declares, not the content |
| Course recipe | Where a course's sources are and what it emphasises, not the package's structure | `~/lecture-bot-instances/<course>/lecture_recipe.md` (private) | Written by an agent under [scope issue #40](https://github.com/opherdonchin/lecture-bot/issues/40); the researcher owns it | Nothing |
| The lecture itself | Its topics, their importance, what the tutor teaches and how it scores | That lecture's `rubric.md` | The agent, reading the sources; then the researcher | The researcher's review |

**So lecture-bot's code does not judge content.** A package with well-formed headings and poor content passes every check, and the tutor will use it. The researcher's review is the only check on content, which the researcher has accepted. [Decision 0002](https://github.com/opherdonchin/lecture-bot/pull/45), not yet merged, records this.

## How a brief becomes a session

1. **A student opens the lecture.** The app [refuses a lecture whose `active` is false](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/main.py#L111-L112) and [does not list it](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/main.py#L75-L83). A missing `active` counts as on.
2. **The app works out the topics** with [`resolve_topic_defs`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L212-L216): the config's `topics` list if there is one, otherwise the brief's headings.
3. **It picks topics for this session** [at random](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L431-L436), up to the instance's `SAMPLED_TOPIC_COUNT` ([7 in PML's example settings](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/deploy/instances/pml.env.example#L48)). A brief with more topics than that loses some, at random, in each session.
4. **The whole brief goes into the tutor's prompt** as [`rubric_text`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L534), on every turn. That is the tutor's only knowledge of the lecture, apart from the context files.
5. **The tutor scores each topic by its ID.** The grade then [takes the student's best four topics](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/docs/grading_policy.md#L45-L47), [whichever they are](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/docs/grading_policy.md#L116).

## The marks inside a brief

A topic in a brief starts like this:

```markdown
### T2. Core result
#### Teach
...
```

- **`### T<n>. <name>`** is the required heading. [`parse_rubric_topics`](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/app/bot_engine.py#L412-L428) reads the ID and name from it. Students see the names as starting choices.
- **`Importance`** was a line under each heading (`core`, `important` or `brief`). The app parses it if it is there and then **uses it for nothing**: sampling and the grade ignore it, and the PML prompt does not mention it. The contract drops it, and L01's brief still has it, harmlessly.
- **`- **Load-bearing:**`**, in *Lecture at a glance*, names the topics the lecture exists to build. It too is only text, but [the PML prompt tells the tutor to prefer those topics](https://github.com/opherdonchin/lecture-bot/blob/40eea206f12a07a5b72c5b0a21810c85f16dccce/prompts/pml_tutor_prompt.md#L38) when choosing where to go next. Nothing guarantees a session reaches them.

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
