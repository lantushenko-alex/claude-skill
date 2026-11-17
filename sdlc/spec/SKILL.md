---
name: sdlc-spec
description: Use when an approved intent.md exists and the user wants a requirements, design, and implementation spec (spec.md, Stage 2 Design of the AI-native SDLC). Reads intent.md, applies organization skills and policies, writes spec.md with a high-level implementation outline (files that change, order of work, risks, tests), and lists areas of concern. Do not write code until the spec is approved.
---

# sdlc-spec — Produce `spec.md` from `intent.md`

`spec.md` compresses requirements, design, and a high-level implementation outline into one document. It records **what was asked for, what was decided, and how it will be built**, and it is the handoff to the engineering team. It is produced from an approved `intent.md` in a single session. Committing it starts Stage 3: Build, where the code is written. PR review later checks the diff for compliance against this file.

Claude writes the spec; the product owner reviews it.

## How `spec.md` works with `intent.md`

The two files are read together, and each fact lives in one file only.

- `intent.md` owns the problem, the proposed outcome, the constraints, and the originator's open questions.
- `spec.md` owns the requirements, the design, the decisions, the implementation outline, and the answers to the intent's open questions.

`spec.md` starts with a link to `intent.md` and points to its sections by name, for example "Constraints in `intent.md`". It does not copy or reword them. `intent.md` stays unchanged after approval; if the spec work shows that the intent is wrong, say so under areas of concern.

Repository conventions for the template and the storage location win over this skill.

## Workflow

1. **Read the committed `intent.md`.** Approval lives in git history: a committed intent is an approved intent. If the file is only a working-tree change, say so and ask whether to continue.
2. **Load organization constraints.** Apply every relevant skill and policy in the session: brand guidelines, security policies, compliance rules, UX standards, and `CLAUDE.md`. If none are available, say so under areas of concern.
3. **Study the existing codebase** where the change lands: current modules, data models, authentication, integration points, tests, and call sites. Reuse what exists over inventing new parts. Confirm that every path you will name exists, or mark it as new.
4. **Search for a mature third-party library** before designing any major piece of functionality from scratch. Major means a whole subsystem or a well-known problem that many teams have already solved: authentication, payments, scheduling, parsing, search, charting, state management, and similar. Do not search for small helpers that a few lines of code cover. Prefer libraries the project already depends on, then the standard library, then a new dependency. Offer the options to the product owner in the spec; do not pick a new dependency silently.
5. **Write `spec.md`** using the template below. Add only what `intent.md` does not already say. Give every open question from `intent.md` an answer or mark it as still open.
6. **Describe areas of concern.** Name every place where two policies contradict each other and you cannot satisfy both. Resolving policy conflicts is the product owner's job, not yours.
7. **Save the file** in the feature folder (see Storage). The product owner reviews the spec against the intent and resolves concerns with policy owners. `intent.md` and `spec.md` are committed together, and a human approves the move to Stage 3. Do not write code before that approval.
8. **Keep the spec true during the build.** When the implementation differs from the spec, update `spec.md` in the same pull request, so the merged diff and the committed spec match.

## Template

```markdown
# Spec: <same title as intent.md>

Intent: [intent.md](intent.md)

## Summary
<Two or three sentences: the chosen solution and the main tradeoff. Do not repeat the problem.>

## Non-goals
<What this change deliberately does not do.>

## Users and scenarios
<Who uses the result and how. One short scenario per user type.>

## Functional requirements
<Numbered, one per line, with ids like FR-1. Use "must", "should", "may". Each one states what the system does to reach the proposed outcome in intent.md.>

## Non-functional requirements
<Performance, availability, security, privacy, accessibility, compliance. Ids like NFR-1. For a constraint from intent.md, write the specific control or number that satisfies it, not the constraint again.>

## Design
### Current state
<How the relevant part of the system works today. Name real modules and services.>
### Proposed change
<Components added or changed, data flow, APIs, data model changes, authentication and authorization.>
### Third-party libraries
<One block per major piece of functionality. Name the candidate libraries found, their license, maintenance state (last release, open issues, adoption), and how they fit the existing stack. State the recommendation: use the library, or build it in the project and why. Write "none needed" when the functionality is small enough to build. Leave the final decision on a new dependency to the product owner.>
### Alternatives considered
<Options rejected and why.>

## Implementation
### Files that change
<One line per file or module with a short note. Mark new ones with (new).>
### Order of work
<Numbered steps. Each step leaves the system working and testable.>
### Risks
<Concrete things that can break and the mitigation for each: rate limits, migrations, shared code, feature flags, rollbacks.>
### Tests
<The tests that prove the acceptance criteria and what each covers. Include manual checks where automation is not possible.>

## Policy compliance
<One line per applied policy or skill: what it required and how the design satisfies it.>

## Acceptance criteria
<Numbered checks an engineer or tester can run. Each maps to at least one requirement.>

## Areas of concern
<Contradicting policies, risks without a mitigation, missing information, dependencies on other teams.>

## Answers to intent questions
<One line per open question in intent.md: a few words that identify the question, then the answer, or "still open" and who should answer. Leave out this section if intent.md has no open questions.>

## Open questions
<New questions found during spec work only. Name who should answer each.>
```

## Content rules

- **Do not restate `intent.md`.** No problem description, no copied outcome, no copied constraints, no copied open questions. Point to the section instead.
- **Every requirement traces to the proposed outcome or to a constraint in `intent.md`.** Otherwise remove it or move it to non-goals.
- **Every requirement is checkable.** Replace "fast" with a number and "secure" with the specific control.
- **Design names real code.** Real files, services, and data stores from the repository.
- **Build from scratch needs a reason.** When the spec builds a major piece of functionality that a known library already covers, write why the library was rejected: license, maintenance state, size, missing features, or a policy conflict.
- **A new dependency is an open decision.** Mark it as a recommendation and list it under open questions with the product owner as the person who answers.
- **Implementation stays high level.** Name files, steps, and tests, but write no code. A short signature or a schema line is fine when it removes ambiguity.
- **Every requirement maps to at least one step and one test.** Drop a step that serves no requirement.
- **Risks come from the code.** Name the specific constraint you found: the rate limit, the migration, the shared helper with many callers.
- **Same names as `intent.md`** for users, systems, and features.

## Storage

Store the spec in the feature folder, next to `intent.md` and any other material about the feature:

```
features/<feature-slug>/
  intent.md
  spec.md
```

When this skill runs as a non-interactive job that opens a pull request, repeat the areas of concern in the pull request description.
