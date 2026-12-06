# install-skills

One command to set up a new project for Claude Code. Run `/install-skills` in the repo root and it:

1. **Installs 13 skills** into `.claude/skills/`, pinned in `skills-lock.json` (`npx skills install` restores them anywhere):
   - [Emil Kowalski](https://github.com/emilkowalski/skills): `animate`, `animation-vocabulary`, `animation-performance`,
     `emil-design-eng`, `find-animation-opportunities`, `improve-animations`, `review-animations`, `remove-animations`,
     `mobile-native`, `pick-ui-library`
   - [`gemini-frontend-design`](https://github.com/google-gemini/demolab) (Google Gemini)
   - [`modern-web-guidance`](https://github.com/googlechrome/modern-web-guidance) (Chrome)
   - [`ui-sdk`](https://github.com/vercel-labs/ui) (Vercel)
2. **Adds a Design contract** to `CLAUDE.md`: `DESIGN.md` in the [design.md](https://github.com/google-labs-code/design.md)
   format is the single source of tokens and rules; components name tokens, never raw values; code tokens are generated
   with `npx @google/design.md export`; `npx @google/design.md lint DESIGN.md` must pass after token changes.
3. **Adds a State contract** to `CLAUDE.md`, for UI, server, jobs and database alike: anything with a lifecycle is a finite
   state machine typed as a discriminated union on `status`; transitions go through one `transition(state, event)` function;
   stored records have an explicit `status` column instead of state inferred from nullable timestamps; no boolean flag pairs
   that allow impossible states; no redundant or hidden state; every `switch` on `status` ends with an exhaustiveness check.

It stops if you're not in the project root, never writes `DESIGN.md` before there is a design, and skips a contract that's
already in `CLAUDE.md`. Ask for extras when you run it: "install-skills plus gsap".

## Install

Copy `skills/install-skills/` to `~/.claude/skills/install-skills/` and type `/install-skills` in a new project.

Or with the [skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add aram-m/install-skills -g
```

Or as a Claude Code plugin (plugin skills are namespaced, so you type `/install-skills:install-skills`):

```
/plugin marketplace add aram-m/install-skills
/plugin install install-skills@install-skills
```

Needs Node (for `npx`). To change the starter set, edit the commands in `SKILL.md`.

## License

MIT. See [LICENSE](LICENSE). The installed skills belong to their authors and keep their own licenses.
