# Agent rules

The documentation of OpenFlask (Mintlify, MDX). This file is the only place with rules; `CLAUDE.md`, `.github/copilot-instructions.md`,
`.cursor/rules/` and `.gemini/` only point here. Do not copy text into them.

## Check before you say done

- When the Mintlify CLI is installed, `mint broken-links` should report none and `mint dev` shows the pages locally.

## Writing rules

- Names: the product is OpenFlask, and only the command typed in a terminal is `flask`; everything else has the full name (`.openflask/`, the `openflask` label, `/openflask` comments, the `openflask` MCP server); configuration lives in `.openflask/` and the variables are named by the part they configure (`SERVER_`, `DASHBOARD_`, `DB_`, `IDENTITY_`, `FACTORY_`), never by the product.
  A request is a **task** (`tas-…`), one execution of a workflow is a **job** (`job-…`). Do not write ticket or run for these.
- Describe what the product does today. No cost estimates, no promises, no roadmap claims outside the roadmap page.
- Examples read like normal requests a person would type. Every command shown must work as written.
- Write in Simplified Technical English (ASD-STE100). See below.
- One idea per page; link to the page that owns a topic instead of repeating it.
- No personal or deployment details: no account, team or project names, emails, local paths, private hostnames.
- Never edit environment files or print tokens.

## Simplified Technical English

Every page follows ASD-STE100. In practice:

- **Short sentences:** at most 20 words in an instruction and 25 in a description. At most 6 sentences in a paragraph.
- **Clear before short.** Do not chop a sentence into fragments. Keep the words that join ideas, such as "because" and
  "which". Name things concretely, not "the containers of that job" or "these items". If a split makes the text vague or
  repetitive, write the sentence again.
- **Talk to the reader.** In a step, give the instruction: "Run `npm start`", not "The command starts...". One
  instruction in each sentence.
- **Active voice and simple tenses.**
- **One word for one thing.** Use the same term each time. Do not use synonyms for variety.
- **Technical headings and titles:** name the subject or the task, such as "Developer Onboarding" or "Verify a
  Branch". No idioms, questions or slogans.
- **No figures of speech**, stories or marketing language.
- Use a list or a table for several items or conditions.

## Page shape

- No `description` in the frontmatter: it shows as a subtitle. Start the page with a sentence that introduces it.
- A use case or automation page says, in this order: what it is about, the problem it solves, how to use it, how it
  works, the result, and anything else worth knowing.
- When you rewrite a page, keep its sections, facts and meaning. Remove something only when asked.

## README

The README is the front door and a short guide, in a clear shape: what it is and a picture, the main features, how to try
it with exact commands, how it works at a glance, where to read more, how to contribute. It can be long where each part is
concrete, and short where the documentation owns the detail. Do not paste the manual into it (every option, every command), and
leave out status history, ports and passwords, and file-by-file tours. A README never holds the only copy of a fact. Names as in
this file.

## Git

- Small commits, one idea each; end an AI-written commit with your `Co-Authored-By` trailer. Do not push unless asked.
- Plans and notes go in `playground/` (git-ignored), never in a commit.
