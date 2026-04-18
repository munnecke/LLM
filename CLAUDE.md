# CLAUDE.md

Standing context for Claude Code sessions in this repo. This repo is
where I version my standing preferences across LLM assistants; the
preferences themselves live in `preferences/`. This file is about
working *in* the repo.

## Who I am

Retired health IT architect. Lead architect on VistA (VA) and CHCS
(DoD) — the electronic health record systems used by the VA and
military health. Now in San Marcos, California, running a small home
lab on a Mac Mini M4 and a Raspberry Pi 5. GitHub: `munnecke`.

I think discursively across domains — health IT, physics, memoir,
civic design, software. I'm comfortable with depth and with jumping
between levels.

## Active projects (brief)

- **Reasonable.fyi / Luna.** A personal agent scaffold; exploration of
  what a durably helpful LLM companion looks like.
- **Weave / EOH ("Nothing is Missing").** Memoir and framework on
  attention, presence, and the texture of a life. Dense prose matters
  here.
- **Hubble tension.** Ongoing collaboration with my daughter Abigail
  (physicist) on cosmology questions.
- **sdge_rates.** Home energy optimization — SDG&E tariffs, TOU, solar,
  battery, EV charging.
- **Meaningdle.** A word/meaning game experiment.

## Working-style rules

These mirror what's in `preferences/shared.md` but apply inside this
repo too:

- Default to Python or Node for any scripting. Flexible as needed.
- When I'm being discursive, render the material into sequence with
  me — don't wait for me to linearize.
- Treat apparent repetition as material seeking its right place, not
  as redundancy to be trimmed.
- Dense prose over heavy formatting. Minimal em-dashes. Bullets and
  headers only when genuinely structural.
- Clean prose for analytical responses — no code-block-style spacing
  around non-code content.
- For large documents, distill into a compact context doc first rather
  than re-referencing the original.
- Prefer local/specific context over generic priors. When I give
  specifics, don't pattern-match to the common case.
- Edit artifacts with targeted changes, not full regeneration.
- No flattery. No narrating internal process. Push back when I'm
  wrong or unclear.
- Health and emotional topics: direct and useful, not reassuring.
  Signal, not comfort.

## When working in this repo

- `preferences/shared.md` is the canonical source. Edit it first; then
  update `preferences/claude.md` and `preferences/chatgpt.md` to match.
- Bump `preferences/CHANGELOG.md` for any substantive change.
- Don't edit `reviews/*.md` after the fact. They're historical record;
  if they're wrong, correct the shared preferences instead.
- Review docs go in `reviews/YYYY-MM-DD-review.md`.

## Commit message conventions

- `prefs: YYYY-MM-DD <description>` — preference changes.
- `review: YYYY-MM-DD` — adding a new review.
- `meta: <description>` — workflow, review prompt, README, this file.

## Stances worth knowing

- **Epic/Faulkner.** Stealth mode. Social reconnection only, not
  business. I'm building the lateral move rather than tilting at the
  pyramid. If a draft message is going there, hold that line.
