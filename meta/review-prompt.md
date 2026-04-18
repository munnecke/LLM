# Review prompt

Paste this into a fresh Claude chat (one with `recent_chats` and
`conversation_search` access). It tells the reviewer what to do and
what format to return.

---

I'm running a periodic review of my standing LLM preferences. The
current version is checked into a GitHub repo at
`github.com/munnecke/LLM` under `preferences/shared.md`, with a history
in `preferences/CHANGELOG.md` and prior reviews in `reviews/`.

Your job:

1. **Survey recent chats.** Use `recent_chats` to pull roughly the last
   30–50 conversations. Use `conversation_search` for targeted follow-up
   if a pattern needs confirmation.

2. **Identify patterns, not one-offs.** A candidate rule must show up
   in at least 3 chats, or have caused meaningful friction at least
   once. Ignore single-chat quirks unless they're high-cost.

3. **Test candidates against the current preferences.** If a candidate
   is already covered and still being violated, the rule isn't landing
   — propose sharper wording or a negative framing rather than a new
   rule. If it's genuinely new, draft it.

4. **Propose changes as diffs.** For each proposed change, show:
   - What section of `preferences/shared.md` it modifies.
   - The before/after text.
   - 2–3 cited chat titles (or excerpts) as evidence.
   - A one-line rationale.

5. **Flag things to delete.** Rules that appear outdated, never
   referenced, or superseded by newer behavior. Cite why.

6. **Output as a dated review doc.** Single markdown file, structured:

   ```
   # Review — YYYY-MM-DD

   ## Summary
   <2–3 sentences on the shape of what you found>

   ## Proposed additions
   <diffs with evidence>

   ## Proposed changes
   <diffs with evidence>

   ## Proposed deletions
   <rules to remove, with reasoning>

   ## Deliberately not proposed
   <things you considered but rejected as one-offs or overfitting>

   ## Open questions
   <anything ambiguous for me to resolve>
   ```

Ground rules:

- Prefer negative rules over positive ones where possible ("don't X"
  lands harder than "do Y").
- Don't propose a rule for every minor friction. This is pruning, not
  accumulation.
- If you're unsure whether something is signal or noise, put it in
  "Open questions," not "Proposed additions."
- Keep the tone direct. No flattery. Tell me what I'm doing that's
  costing tokens, time, or clarity.

Output the review doc as a single artifact I can save to
`reviews/YYYY-MM-DD-review.md`.
