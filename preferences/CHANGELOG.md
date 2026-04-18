# Changelog

All notable changes to `preferences/` are recorded here. Versions
are informal: minor bumps for additions/removals, patch bumps for
wording edits.

## 0.1.0 — 2026-04-17 — Initial

First codified version, drawn from a review of ~35 recent chats on
claude.ai.

### Established
- Working-style rules: Python/Node default, discursive-to-sequential
  rendering, repetition-as-placement, dense prose, minimal em-dashes.
- Context-handling rules: distill large docs, prefer local context,
  targeted edits over regeneration.
- Token-economy rules: suggest new chats on deliverable completion;
  don't repeat large files.
- Tone rules: no flattery, no internal-process narration, direct on
  health/emotional topics.
- Writing rules: memoir (dense prose, no names/amounts, tech detail to
  appendices) vs policy/memo (load-bearing first, flagged sourcing).
- Active projects list and Epic/Faulkner stealth-mode stance.

### Derived from observed friction
- "Prefer local context over generic priors" came from repeated
  pattern-matching to the common case when specifics were given.
- "Distill large documents first" came from token costs on re-referenced
  PDFs across multi-turn chats.
- "Suggest new chat on deliverable completion" came from Opus-quota
  exhaustion mid-project.
