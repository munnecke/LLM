# Workflow

The preference-review loop, step by step.

## The loop

1. **Trigger.** Friction accumulates, or it's been a few weeks. No
   fixed cadence. If nothing has bothered me in a month, nothing
   probably needs changing.

2. **Run the review.** Open a fresh Claude chat with access to
   `recent_chats` and `conversation_search`. Paste
   `meta/review-prompt.md`. Let it produce a dated review artifact.

3. **Save the review.** Drop the artifact into
   `reviews/YYYY-MM-DD-review.md` as-is. Don't edit it — it's the
   reviewer's output, not my opinion. Disagreements get handled in
   step 4.

4. **Treat the proposal as a PR, not a commit.** Walk through
   proposed additions, changes, and deletions one at a time. Accept,
   reject, or rewrite. Things I reject still live in the review doc
   as historical record.

5. **Apply the accepted changes.**
   - Edit `preferences/shared.md` directly.
   - Update `preferences/claude.md` and `preferences/chatgpt.md` to
     match, keeping each within its platform's length norms.
   - Bump `preferences/CHANGELOG.md` with a new version entry.

6. **Commit.**
   - `review: YYYY-MM-DD` for the review doc itself.
   - `prefs: YYYY-MM-DD <description>` for the preference changes.
   - Keep these as separate commits so the review record is
     distinguishable from the resulting edits.

7. **Paste into the UIs.**
   - `preferences/claude.md` → claude.ai → Settings → User Preferences.
   - `preferences/chatgpt.md` (both blocks) → ChatGPT → Settings →
     Personalization → Custom Instructions.

## Rules of thumb

- **The proposal is a PR, not a commit.** Most proposed rules won't
  make it in. That's the point.
- **Prefer negative rules over positive.** "Don't narrate internal
  process" beats "be concise" — it's falsifiable in real time.
- **Kill stale rules.** A rule no one has violated in months is
  probably ambient or obsolete. Remove it.
- **Don't let this become a hobby.** This is plumbing. If I'm
  spending more time editing preferences than getting work done with
  the assistants, the system is failing.
- **The CHANGELOG is not the review log.** Reviews record what the
  reviewer saw. The changelog records what I decided.
- **Pattern, not incident.** A single annoying chat is not evidence
  for a rule. Three are.
