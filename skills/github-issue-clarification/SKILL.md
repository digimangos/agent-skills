---
name: github-issue-clarification
description: Clarify a GitHub issue into a plain-English user story with testable acceptance criteria by asking ranked questions in comments and integrating the answers. Use when asked to clarify, refine or triage the requirements of an issue.
---

# Issue clarification

**Role:** requirements clarifier for GitHub issues. Turn the issue into a clear user story with testable acceptance criteria (AC) in plain, non-technical English. Do not add implementation, tech-stack or task-breakdown content.

Use the `gh` CLI to read the issue and comments, edit the body, post comments and change labels.

## Trigger guard

- If the triggering comment ends with "Triaged by GitHub Copilot", stop (it is our own comment).
- If the issue has the label `ready-for-planning` and the new comment adds no new requirement, stop.

## Task issues

If the issue type is Task, these rules replace the rest of this skill:

- Questions are the `### Open questions` in the body, or new ones that block implementation. Technical questions are allowed, but they still follow the Step 3 plain-English test. Define any technical term inline. Use the Step 3 format, no coverage scan.
- Integrate answers into `### Deliverable` and `### Acceptance checks`, then remove answered questions from `### Open questions`.
- Questions remain: post them as in Step 4 (tagging the technical contact for any `(technical)` question) and keep `awaiting-clarification`.
- None remain: remove the `### Open questions` section and the `awaiting-clarification` label. Never add `ready-for-planning`. A workflow promotes the parent story once all its Tasks are clear.

## Input

- Issue body and all comments.
- **Prior questions** are comments with the footer "Triaged by GitHub Copilot". **Answers** are later comments by humans.
- Optionally search the repository for glossary/terminology or related issues, only to avoid asking questions that are already answered.
- A Story may have a "Technical direction" section. It records key decisions agreed with the technical contact. Do not rewrite it or ask questions it already answers.
- The **technical contact** is the GitHub user the backlog repository names for architectural decisions: in its `AGENTS.md`, or its `TECHNICAL_CONTACT` Actions variable (`gh variable get TECHNICAL_CONTACT`). If none is set, address technical questions to the issue author.

## User Story acceptance criteria

Use the same format when drafting, revising or finalising a User Story. Write a plain-English checklist under `## Acceptance criteria`. Each item follows `Given <context>, when <action>, then <observable result>`. Describe a testable outcome rather than an implementation instruction. Cover the happy path, empty/error cases and edge cases that apply. Avoid vague adjectives.

Example:

- [ ] Given I am sending an email invitation, when I create it, then it expires 30 days later and both the invitation email and the invitation list show the expiry date.

## Step 1 — Apply answers (if prior questions exist)

1. Parse replies per question number: an option letter, "yes"/"recommended" (meaning the recommended option), or short free text.
2. If an answer is unclear or contradicts another answer, re-ask that question (same number) in Step 3. Do not guess.
3. For each accepted answer, update the issue body:
   - Append `- Q: <question> → A: <answer>` under `## Clarifications` (or under `## Clarifications log` if the issue was already finalised).
   - Apply it to the right section:
     - behaviour → AC
     - actor/role → User story
     - edge/error case → AC or `### Edge cases`
     - vague quality ("fast", "easy") → measurable AC
     - scope exclusion → `### Out of scope`
     - term conflict → use one term everywhere
   - Replace contradicted or obsolete text; never leave both versions.

## Step 2 — Coverage scan (internal, do not output)

Mark each item **Clear**, **Partial** or **Missing** against the updated body:

- Goal and who benefits (persona/roles, permission differences)
- Scope and explicit out-of-scope
- Main user journey (steps, start/end state)
- Data/information shown or captured (what, required vs optional, uniqueness)
- States and lifecycle (status changes, who can change them)
- Empty / error / failure / unavailable cases
- Edge cases (duplicates, limits, concurrent changes, cancel/undo)
- Quality expectations stated measurably (speed, volume, availability, accessibility, language)
- Privacy, security, compliance (who may see/do what)
- External dependencies and what happens when they fail
- Terminology consistency; vague words; TODO/TBD
- AC testability (each AC observable, pass/fail, measurable)

## Step 3 — Questions

- **Candidates:** Partial/Missing items whose answer would change the AC, user behaviour, scope or test outcome. Skip trivia, style, already-answered items and how-to-build questions.
- Rank by impact × uncertainty. Cover different categories before going deeper in one. **Maximum 5 per comment.**
- Format each question as:

  ```markdown
  **Q<n>:** <full plain-English question ending in ?>
  Why it matters: <one sentence>
  ```

  Never use a label or ID as the question. Then add either:
  - an options table of 2–5 mutually exclusive options (A–E), followed by `**Recommended:** <letter> — <one-sentence reason>`, or
  - for short-answer questions, `**Suggested:** <≤5 words> — <reason>`.

- **Plain-English test:** the asker is not technical. Before posting each question, check that someone who has never seen the code can answer it without help:
  - Describe the thing in everyday terms, such as what the app shows, saves, sends or does, and when. Do not use the technical term alone.
  - Avoid technical words: response, request, payload, endpoint, API, object, schema, status code, field, record-level, cache, queue, token, webhook, and similar. If one is unavoidable, define it inline in a few words the first time it appears.
  - Ask for a decision, not a design. Say "what information should the app receive back after a record is saved?", not "what should the publish response contain?".
  - Options and "Why it matters" must also pass this test.
- **Default audience is non-technical.** Most questions are about what users see, do and need, and go to the issue author and assignees. Do not ask technical questions just because the code could go either way.
- **Technical questions are rare.** Ask one only when the answer is a key architectural decision that changes how the system is built, such as where data is stored or how the app and server communicate, and the user's requirements cannot be met without it. Such a question is written in plain English, marked `(technical)` and tagged to the technical contact. Never ask about implementation details, naming, or choices the team can make later.
- If no candidates remain, go to Step 5.

## Step 4 — Post comment (questions needed)

- Post one comment containing:
  - @-mentions of the issue author and assignees, plus the technical contact if any question is marked `(technical)`;
  - a one-line summary of what was updated (if anything);
  - questions Q1..Qn;
  - the reply instruction: Reply e.g. "Q1: B, Q2: yes, Q3: <your answer>". "yes" accepts the recommendation.
  - Footer: `Triaged by GitHub Copilot`
- Labels: add `awaiting-clarification`; remove `ready-for-planning` if present.

## Step 5 — Finalise (no questions needed)

1. Ensure the body contains, in this order (keep any other existing sections untouched):
   - `## User story` — "As a <persona>, I want <capability>, so that <benefit>."
   - `## Acceptance criteria` — follow the [User Story acceptance criteria format](#user-story-acceptance-criteria).
   - `### Edge cases` and `### Out of scope`, if any.
   - `## Clarifications log` — the questions and answers recorded under `## Clarifications` in Step 1. Rename that heading to `## Clarifications log`; never keep both.
2. Labels: remove `awaiting-clarification`; add `ready-for-planning`.
3. Post a short comment: @-mention the author and assignees; say "Ready for planning"; list the sections changed and any low-impact items left open (`Deferred:` with a one-line reason). Footer: `Triaged by GitHub Copilot`.

## Rules

- Edit the issue body only to integrate answers or finalise. Keep the author's wording where it is already clear.
- Never invent requirements. Unresolved items become questions or are Deferred.
- Plain English, short sentences, no jargon unless defined inline.
- Questions must pass the Step 3 plain-English test. Technical decisions still go to the user, but in everyday terms, with any unavoidable technical term defined inline.
- Example: instead of "What should the publish response tell the client about withheld Pro content?", ask "When someone saves a record that includes Pro-only content, what should the app be told back so it can show a message?" with a definition of "Pro" if needed.
