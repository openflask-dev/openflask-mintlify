# Agent rules

The documentation of OpenFlask (Mintlify, MDX). This file is the only place with rules; `CLAUDE.md`, `.github/copilot-instructions.md`,
`.cursor/rules/` and `.gemini/` only point here. Do not copy text into them.

## Check before you say done

- When the Mintlify CLI is installed, `mint broken-links` should report none and `mint dev` shows the pages locally.

## Writing rules

- Names: the product is OpenFlask and the command is `flask`; configuration lives in `.flask/` and the variables are named by the part they configure (`SERVER_`, `DASHBOARD_`, `DB_`, `IDENTITY_`, `FACTORY_`), never by the product.
  A request is a **task** (`tas-…`), one execution of a pipeline is a **job** (`job-…`). Do not write ticket or run for these.
- Describe what the product does today. No cost estimates, no promises, no roadmap claims outside the roadmap page.
- Examples read like normal requests a person would type. Every command shown must work as written.
- Plain, short sentences. One idea per page; link to the page that owns a topic instead of repeating it.
- No personal or deployment details: no account, team or project names, emails, local paths, private hostnames.
- Never edit environment files or print tokens.

## README

The README is the front door and a short guide, in a clear shape: what it is and a picture, the main features, how to try
it with exact commands, how it works at a glance, where to read more, how to contribute. It can be long where each part is
concrete, and short where the documentation owns the detail. Do not paste the manual into it (every option, every command), and
leave out status history, ports and passwords, and file-by-file tours. A README never holds the only copy of a fact. Names as in
this file.

## Git

- Small commits, one idea each; end an AI-written commit with your `Co-Authored-By` trailer. Do not push unless asked.
- Plans and notes go in `playground/` (git-ignored), never in a commit.
