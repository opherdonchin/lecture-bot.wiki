| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

Every time a student sends a message, lecture-bot asks the OpenAI model for the tutor's reply. It needs more than text back: it needs the message to show the student, an update to the tutoring state (evidence and mastery per topic), and a private record of the tutor's reasoning. So it asks the model to answer with a single **JSON object**, a small structured document such as:

```json
{"assistant_message": "Good. Now why does conditioning shrink the variance?",
 "updated_state": {"mastery": {"T3": 60}},
 "private_artifact": {"...": "..."}}
```

The app then **parses** that text: it turns it into data it can use. If parsing fails, the app cannot tell what the tutor said, and the student sees the fallback message "The app cannot connect to the backend AI…".

**What goes wrong.** The app asks for *JSON mode* (`response_format={"type": "json_object"}`). JSON mode makes the model write well-formed JSON, but it does not stop the model from continuing after its answer is complete. Occasionally the model writes the whole reply object and then starts a second one:

```text
{"assistant_message": "...", "updated_state": {...}, "private_artifact": {...}}{"assistant_message": ...
```

Python's strict parser, `json.loads`, accepts a text only if it is *exactly one* JSON value, so it rejects this with the error **"Extra data"**. The first object was perfectly good.

In the Statistics production log for spring 2026 this happened **268 times**, out of about 12,600 tutor messages. Wherever the log's excerpt shows the whole first object, it has exactly the expected parts and a second object follows. Why the model sometimes continues is not documented. It is a known behavior of JSON mode, more likely in long replies, and the tutor's replies are long because they include the private record.

## The fixes

1. **Read the first object, ignore the rest** ([issue #21](https://github.com/opherdonchin/lecture-bot/issues/21)). Python's `json.JSONDecoder().raw_decode` reads one JSON value from the start of a text and reports where it ended. The app keeps that object if it has the parts it needs, and logs, without content, that extra text was discarded. This recovers every one of the 268 failures and is a small change. It is the recommended immediate fix.
2. **Structured Outputs.** Instead of JSON mode, the request can include a **JSON schema**, an exact description of the object's fields, with `"strict": true`. The API then constrains generation to exactly one object matching the schema, so this failure cannot happen. It is the robust long-term solution. But strict schemas require every field to be named in advance, and the tutor's mastery and evidence updates are keyed by topic IDs that differ from lecture to lecture. Adopting it would change the agreed contract between the backend and the tutor prompt, so it belongs with later tutor work, not a bug fix.

## Why we need it

Every fallback message interrupts a student's graded session. Recovering the reply is invisible to the student and loses nothing.

## Where it appears

- The three model calls in `app/bot_engine.py`: the tutor turn, topic scoring and the final report.
- The contract the reply must follow: `docs/backend_tutor_contract.md`.

## Sources

- OpenAI API documentation: [Structured Outputs, and how it differs from JSON mode](https://platform.openai.com/docs/guides/structured-outputs).
- Python documentation: [`json.JSONDecoder.raw_decode`](https://docs.python.org/3/library/json.html#json.JSONDecoder.raw_decode).
