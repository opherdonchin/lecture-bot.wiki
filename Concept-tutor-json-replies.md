| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |

## The idea

Every time a student sends a message, lecture-bot asks the OpenAI model for the tutor's reply. It needs more than text back: it needs the message to show the student, an update to the tutoring state (evidence and mastery per topic), and a private record of the tutor's reasoning.

Since [PR #38](https://github.com/opherdonchin/lecture-bot/pull/38), the tutor replies in the **tagged format**: the message as plain text between two tags, then one **JSON object**, a small structured document, holding the rest:

```text
<assistant_message>
Good. Now why does conditioning shrink the variance?
</assistant_message>
{"updated_state": {"mastery": {"T3": 60}}, "private_artifact": {"...": "..."}}
```

The app then **parses** that text: it turns it into data it can use. If it finds no message at all, it cannot tell what the tutor said, and the student sees the fallback message "The app cannot connect to the backend AI…".

## What went wrong with JSON-only replies

Tutor replies used to be a single JSON object with the message inside it, requested through *JSON mode* (`response_format={"type": "json_object"}`). That failed in two ways.

**Garbled escapes.** Inside a JSON string every backslash must be escaped, and the model sometimes wrote a garbled escape instead. With LaTeX in the message, the student then saw a control character in place of a symbol ([backend contract §3](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md#L99)). This is why the message moved outside the JSON.

**A second object.** JSON mode makes the model write well-formed JSON, but it does not stop the model from continuing after its answer is complete. Occasionally it wrote the whole reply object and then started another:

```text
{"assistant_message": "...", "updated_state": {...}, "private_artifact": {...}}{"assistant_message": ...
```

Python's strict parser, `json.loads`, accepts a text only if it is *exactly one* JSON value, so it rejected this with the error **"Extra data"**, although the first object was perfectly good. In the Statistics production log for spring 2026 this happened **268 times**, out of about 12,600 tutor messages. Why the model sometimes continues is not documented. It is a known behavior of JSON mode, more likely in long replies.

## How it works now

- **Tutor turns:** [`parse_tagged_reply`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/bot_engine.py#L275-L299) takes the message from between the tags. It reads the state object with [`raw_decode`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/bot_engine.py#L261-L272), which reads one JSON value from the start of a text and ignores what follows, so a second object no longer causes a failure. It also tolerates missing tags and up to three missing closing braces. The backend [no longer asks for JSON mode](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md#L97) on these turns.
- **Which prompts this covers:** the tagged format is part of [backend contract 0.6.1](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md#L15). Statistics is pinned to `v0.6.0`, so it still runs the older JSON-only code until [scope issue #39](https://github.com/opherdonchin/lecture-bot/issues/39) regenerates its prompt.
- **Topic scoring and the final report:** these [still use](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/bot_engine.py#L947-L957) JSON mode and [`json.loads`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/bot_engine.py#L1130-L1140), so the "Extra data" failure remains possible there. [Issue #21](https://github.com/opherdonchin/lecture-bot/issues/21), open, proposes reading the first object for them too.
- **Structured Outputs:** a request can instead include a **JSON schema** with `"strict": true`, which constrains generation to one matching object. It requires every field to be named in advance, and the tutor's updates are keyed by topic IDs that differ from lecture to lecture. [Issue #23](https://github.com/opherdonchin/lecture-bot/issues/23), open, tracks it.

## Why we need it

Every fallback message interrupts a student's graded session. Recovering the reply is invisible to the student and loses nothing.

## Where it appears

- The three model calls in [`app/bot_engine.py`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/app/bot_engine.py): the tutor turn, topic scoring and the final report.
- The contract the reply must follow: [`docs/backend_tutor_contract.md`](https://github.com/opherdonchin/lecture-bot/blob/8e8be3240e5fe593a4f1c1b088e066ff6bae6ba2/docs/backend_tutor_contract.md).
- Related: [[Concept-tutor-contracts]].

## Sources

- OpenAI API documentation: [Structured Outputs, and how it differs from JSON mode](https://platform.openai.com/docs/guides/structured-outputs).
- Python documentation: [`json.JSONDecoder.raw_decode`](https://docs.python.org/3/library/json.html#json.JSONDecoder.raw_decode).
