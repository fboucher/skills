---
name: suggest-improvements
description: Reviews an app and its repository to suggest new features, UX fixes and user-facing refactoring, ranked by value and effort. Use when the user asks how to improve an app, wants feature ideas, or mentions "suggest improvements".
---

# Suggest Improvements

Report only. Do not modify code, open issues or create pull requests unless the user asks after reading the report.

## 1. Ask before starting

First skim the README so the proposed defaults fit this app. Then ask all questions in one message, each with its default. The user can reply "go" to accept them all. Skip anything already answered, then wait for the reply.

| Question | Default |
| --- | --- |
| Which repository? | The current one |
| What does the app do? | Your summary from the README and code |
| Who uses it? | Your best guess from the README and code |
| Goals or pain points? | None given: look across features, UX and reliability |
| Anything off limits? | No framework change, no new paid services |

Restate the final answers in a few lines, then continue without further confirmation.

## 2. Understand the app

- Read the README, docs, source, configuration and tests.
- Review open and closed issues, pull requests and discussions, so you don't repeat ideas already tracked or rejected.
- Run the app if you can and walk through the main user flows. If you can't, say so.
- Summarize what the app does and its main flows.

## 3. Find opportunities

- **Features** that solve a real need for these users.
- **UX friction**: confusing flows, too many steps, weak error messages, missing feedback or loading states, accessibility, responsive layout.
- **Refactoring** with a visible effect for users (speed, reliability, consistency), or that clearly makes such improvements easier. Skip cosmetic code cleanup.

## 4. Report

Give at most 10 suggestions, ranked by user value relative to effort. For each:

- Title and type (feature, UX, refactor)
- The problem, with evidence (file paths, issue numbers or steps to reproduce)
- The proposed change
- User benefit
- Effort (S, M, L) and risks
- How we'd know it worked

Then list the top 3 quick wins and 1 bigger bet.

## Rules

- Base every suggestion on something observed in this app, not generic best practices.
- Label what you verified and what you're assuming.
- List unclear points as questions at the end.
- Fewer strong suggestions are better than a full list.

## After the report

Offer to create issues for the suggestions the user picks.
