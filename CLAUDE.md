# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

# Project-specific rules

## Saving work in progress

The user continues work from different devices (desktop, tablet), and cloud session containers can be reset, which loses uncommitted changes.

- Commit unfinished work to the development branch and push it there, so it can be picked up from any device. Do this after each meaningful step; don't leave changes only in the working tree.
- Pushing the development branch does not deploy. Only `main` deploys (GitHub Pages), so merge into `main` and push it only when the user says "배포해" or "푸시해".
- At the start of a session, fetch the development branch and continue from it.

## Loadout code ID table (`js/loadout-code-ids.js`)

Shared loadout codes (`HSD-…`) store each item, variant, and ammo as its position in `LOADOUT_CODE_IDS`.

- When adding a new item, weapon variant, or ammo id to `js/data.js`, append that id to the **end** of `LOADOUT_CODE_IDS`.
- Never reorder or delete entries, even for removed items; codes people already posted would decode to the wrong items.
- A missing id still works (the code falls back to the full id) but makes codes longer.

## Update log (CHANGELOG in `js/app.js`)

The user-facing update log is the `CHANGELOG` array in `js/app.js`. Entries are shown in the site's update-log popup, so write them for site visitors, not for developers.

- **One change per entry, one line each.** Never cram several changes into one long sentence. Entries sharing the same date are shown grouped under that date.
  ```js
  { date: "10.6", text: "소음기 무기 고속탄 피해량 정정(베테를리/프론티어/나강/본하임/메이너드/센테니얼 쇼티)" },
  { date: "10.6", text: "베테를리·프론티어·본하임·센테니얼 쇼티 소음기 고속탄 탄속 정정" },
  { date: "10.6", text: "센테니얼 쇼티 사일런서 기본 피해 정정" },
  ```
- **Short and plain.** State what changed (target + kind of change). No implementation notes, reasoning, or internal remarks (e.g. "비워 둠"), unless the user explicitly asks to mention something (such as the data source).
- **Format:** `{ date: "M.D", text: "..." }`, newest first (new entries go at the top).
- **Date:** use today's real date from the `date` command, never an assumed one.
- **Merging into a previous entry:** when the user says to merge new work into the last entry ("저번 내역에 합치고"), edit that entry's lines instead of adding a new date.
- Add entries only when the change is going out (deploy), and only for user-visible changes.
- Don't add a new entry for a follow-up fix to something just deployed (e.g. cleaning up the layout of a feature released the same day); the user treats it as part of the earlier entry.
