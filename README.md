# LLM

Versioned standing preferences for LLM assistants — Claude, ChatGPT, and
whatever comes next. The goal: stop rewriting the same guidance into
every chat's system prompt, and stop letting each platform's UI become
the source of truth for how I want to be worked with.

## Structure

```
CLAUDE.md               Standing context for Claude Code sessions in this repo.
README.md               You are here.
preferences/
    shared.md           Canonical, platform-neutral version. Edit this first.
    claude.md           Derived — paste into claude.ai User Preferences.
    chatgpt.md          Derived — paste into ChatGPT Custom Instructions.
    CHANGELOG.md        Versioned history of preference changes.
meta/
    review-prompt.md    Reusable prompt for running a review in a fresh chat.
    workflow.md         The review loop, step by step.
reviews/
    YYYY-MM-DD-review.md   Output of each review run.
```

## Workflow

1. Every few weeks (or when friction accumulates), paste
   `meta/review-prompt.md` into a fresh Claude chat with access to
   recent conversations.
2. The reviewer produces a dated file in `reviews/` proposing changes
   as diffs against `preferences/shared.md`.
3. Review the proposal like a PR. Accept, reject, or edit.
4. Commit the accepted changes. Bump `CHANGELOG.md`.
5. Paste the updated `preferences/claude.md` and `preferences/chatgpt.md`
   into each platform's UI.

Details in [meta/workflow.md](meta/workflow.md).

## Why a repo

Three reasons:

- **Diffability.** I can see what changed and why, and roll back.
- **Portability.** When a new assistant shows up, I don't have to
  reconstruct my preferences from memory.
- **Friction visibility.** A review that keeps proposing the same
  rule is a signal the rule isn't landing — worth noticing.

## Commit conventions

- `prefs: YYYY-MM-DD <description>` — changes to `preferences/`.
- `review: YYYY-MM-DD` — adding a new review doc.
- `meta: <description>` — changes to workflow, review prompt, README.
