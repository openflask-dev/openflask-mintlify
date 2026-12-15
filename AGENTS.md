# Agent rules

The documentation of OpenFlask (Mintlify, MDX). This file is the only place with rules; `CLAUDE.md`, `.github/copilot-instructions.md`,
`.cursor/rules/` and `.gemini/` only point here. Do not copy text into them.

## Check before you say done

- `mint broken-links` must report none. `mint dev` shows the pages locally.
- A Git hook runs `mint broken-links` before every push. Turn hooks on once with `git config core.hooksPath .githooks`. Do not skip them.

## Writing rules

- Names: the product is OpenFlask and the command is `flask`; configuration lives in `.flask/` and the variables are `OPENFLASK_*`.
  A request is a **task** (`tas-…`), one execution of a pipeline is a **job** (`job-…`). Do not write ticket or run for these.
- Describe what the product does today. No cost estimates, no promises, no roadmap claims outside the roadmap page.
- Examples read like normal requests a person would type. Every command shown must work as written.
- Plain, short sentences. One idea per page; link to the page that owns a topic instead of repeating it.
- No personal or deployment details: no account, team or project names, emails, local paths, private hostnames.
- Never edit environment files or print tokens.

## Git

- Small commits, one idea each; end an AI-written commit with your `Co-Authored-By` trailer. Do not push unless asked.
- Plans and notes go in `playground/` (git-ignored), never in a commit.
