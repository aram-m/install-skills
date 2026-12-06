---
name: install-skills
description: Install my starter web-UI skills (Emil's animation/design skills, gemini-frontend-design, modern-web-guidance, ui-sdk) into the current repo's .claude/skills, and add the DESIGN.md contract (Google's design.md linter) and the explicit-state contract to its CLAUDE.md. Use when setting up a new project, or when the user asks to install, add or set up skills in this repo/project.
---

# Install skills into this repo

## 1. Check where you are

Run from the project root: `git rev-parse --show-toplevel` must equal `pwd`. If it doesn't, or this isn't a repo yet, ask the user
which folder first. Never install into `~` or a folder that only holds other projects.

## 2. Install

```bash
npx -y skills@latest add emilkowalski/skills -s animate animation-vocabulary animation-performance emil-design-eng find-animation-opportunities improve-animations review-animations remove-animations mobile-native pick-ui-library -a claude-code -y
npx -y skills@latest add google-gemini/demolab -s gemini-frontend-design -a claude-code -y
npx -y skills@latest add googlechrome/modern-web-guidance -s modern-web-guidance -a claude-code -y
npx -y skills@latest add vercel-labs/ui -s ui-sdk -a claude-code -y
```

- Skills are copied into `./.claude/skills/<name>` and pinned in `./skills-lock.json`.
- The skills.sh audit prints WARN lines but doesn't block; show the user any HIGH/CRITICAL ones. A Node `EBADENGINE` warning is harmless.
- "Skill not found" means upstream renamed it: run `npx -y skills@latest add <source> -l`, tell the user what's there now, don't guess.
- If the user names an extra skill, install it the same way (`add <owner/repo> -s <name> -a claude-code -y`).

## 3. Design contract (DESIGN.md + linter)

Append this section to the repo's `CLAUDE.md` (or `AGENTS.md` if that's the one the repo uses; create `CLAUDE.md` if neither exists).
Skip it if a `## Design contract` section is already there.

```markdown
## Design contract

- Read `DESIGN.md` before any visual work. It is the single source of design tokens and rules.
- `DESIGN.md` uses the design.md format (`npx @google/design.md spec`): tokens in the YAML front matter, rules and their reasons in the body.
- A component names a token, never a raw value. Generate code tokens from it instead of retyping them:
  `npx @google/design.md export DESIGN.md --format css-tailwind` (or `css-vars`).
- After changing tokens or component-token references, run `npx @google/design.md lint DESIGN.md` and fix every error before calling it done.
- Write the user's design corrections back into `DESIGN.md` (rule + why), so the next session doesn't repeat them.
```

Don't write `DESIGN.md` itself now: it gets written when the visual direction is chosen (with `gemini-frontend-design`), then linted.
If the repo already has one, run the lint once and report errors/warnings.

## 4. State contract (explicit state)

Append this section to the same file, right after the Design contract. Skip it if a `## State contract` section is already there.

```markdown
## State contract

State is explicit everywhere (UI, server, background jobs, database): anything with a lifecycle is always in exactly one named state.

- Anything that moves through stages is a finite state machine, typed as a discriminated union on `status`:
  async calls (fetch, submit, upload), multi-step UI (wizard, onboarding, checkout), and domain records and processes
  (order, subscription, payment, job, sync, connection), e.g.
  `type State = { status: "idle" } | { status: "loading" } | { status: "success"; data: Data } | { status: "error"; error: Error }`.
  Data that belongs to one state lives only in that state (`error` exists only when `status === "error"`).
- Transitions live in one place: a pure `transition(state, event)` function (or reducer) returns the next state and rejects
  moves that aren't allowed. Nothing else sets `status` directly.
- Stored state is explicit too: a `status` column limited to the allowed values (enum or CHECK constraint), never inferred from
  which nullable fields (`paid_at`, `cancelled_at`, `deleted_at`) happen to be set. Timestamps record when a transition
  happened; they don't decide the state.
- No pairs of boolean flags (`isLoading`, `isError`, `isActive`, `isCancelled`…) that together allow impossible states. One `status` instead.
- Never store redundant state: anything computable from other state is computed, not kept in sync (in React: during render, not in an effect).
- No hidden state: no module-level variables that functions read or change behind the caller's back. State is passed in and returned.
- Every `switch` on `status` ends with an exhaustiveness check, so a new state that isn't handled is a type error:
  `default: { const _exhaustive: never = state; return _exhaustive; }`

Plain data with no lifecycle (a name, a list, settings) stays plain data; don't wrap it in a state machine.
```

## 5. Finish

`ls .claude/skills`, report what was installed and anything that failed. Remind the user to commit `.claude/skills/`,
`skills-lock.json` and the CLAUDE.md changes, and that a running session may need a restart to see the new skills.
