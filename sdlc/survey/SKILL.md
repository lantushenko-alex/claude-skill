---
name: sdlc-survey
description: Use when the user wants to check that they know the technologies a task depends on, before they review a spec or start to build ("survey", "do I know enough for this task", "check my knowledge"). Lists the technologies of the task, looks in memory for the ones the user has used before, asks short questions about the ones that are probably new, explains the gaps, and records the result in memory.
---

# sdlc-survey — Check what you know before you build

A person who approves a spec or reviews a diff must understand the technology under it. The survey finds the technologies of a task that are probably new for the user, and checks whether the user knows how they work.

The rule is simple: a technology with no record in memory is probably new, so it is worth a check.

The survey writes no file to the feature folder. Its result is a short report in the conversation and one memory record per technology.

Run it at any stage. It is most useful after `spec.md` is written and before it is approved, because the spec names the technologies.

## Workflow

1. **Find the task.** Read `spec.md` in the feature folder. If it does not exist, read `intent.md`. If neither exists, use the task description from the conversation. If the task is unclear, ask.
2. **List the technologies** the task depends on: languages, frameworks, libraries, databases, protocols, infrastructure, and external services. Keep only the ones where a wrong understanding leads to a wrong decision in this task. When a technology is large, name the part the task uses: "PostgreSQL row-level security", not "PostgreSQL".
3. **Look in memory** for each technology and give it one state:
   - `known`: memory records that the user knows it. Skip it.
   - `has gaps`: memory records open gaps. Check only those gaps.
   - `probably new`: memory has no record of it. Check it.

   A memory record about other work also counts when it shows that the user worked with the technology.
4. **Show the list** with the state of each technology and the reason, before you ask any question. The user may correct it. If the user says they know a technology, accept that, record it as `known`, and ask no questions about it.
5. **Ask questions** about each technology that is left (see Question rules).
6. **Explain the gaps.** After the answers for one technology, say what is right, correct what is wrong in plain words, and link the official documentation page for each gap.
7. **Report** (see Report).
8. **Record the result in memory** (see Memory record).

The survey does not block the work. The user decides whether to read first or to continue.

## Question rules

- **One technology at a time,** two or three questions each. Wait for the answers before you move on.
- **Ask how it works,** not what a call is named.
  - Good: "What happens to a message when the consumer stops before it commits the offset?"
  - Bad: "Which method commits the offset?"
- **Tie each question to the task.** Ask about the behavior that this task depends on.
- **Do not put the answer in the question.**
- **"I do not know" is a valid answer.** Record the gap and continue.
- **No scores.** The survey finds what to read, it does not grade the user.
- **Check the official documentation before you judge an answer** when the technology is recent or changes often. Your own knowledge may be old.

## Report

One line per technology, then the reading list:

```markdown
| Technology | State | Gaps |
|---|---|---|
| Apache Kafka consumer groups | has gaps | offset commit, redelivery after a consumer stops |
| PostgreSQL row-level security | known | |

Read before you continue:
- Kafka offset management: <link to the official page>
```

## Memory record

Save one record per technology in the persistent memory of the session, as a fact about the user. If a record for the technology already exists, update it and do not create a second one.

```markdown
Technology: Apache Kafka consumer groups
State: has gaps
Checked: 2026-12-25, survey for features/order-events
Evidence: explained partitions correctly, did not know when offsets are committed
Gaps: offset commit, redelivery after a consumer stops
```

- **State** is `known` or `has gaps`. Never record `probably new`: it only means that there is no record.
- **Checked** holds the full date and the task.
- **Evidence** says how the state was decided: answers in the survey, or the user's own statement.
- **Gaps** lists what is still open. Leave out this line when the state is `known`.

If the session has no persistent memory, say so, treat every technology as `probably new`, and tell the user that the result is not kept.
