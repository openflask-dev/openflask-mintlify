# OpenFlask documentation

The documentation site for OpenFlask, built with [Mintlify](https://mintlify.com) and published at
https://docs.openflask.dev.

## Preview locally

```bash
npx mint dev            # http://localhost:3000
npx mint broken-links   # check links before pushing
```

## Layout

Five tabs, written in Simplified Technical English (ASD-STE100) and one style (Title Case headings, the reader as the
actor, "Next Steps" cards at the end of a page):

- **Home**: `introduction.mdx`, `quickstart.mdx`, `system-overview.mdx`, `faq.mdx`;
  `use-cases/` (what you can do with a task) and `automations/`
- **Cloud Backend**: `backend/` (overview, architecture, Docker, authentication), `config/` (configuration and
  extending), `integrations/`, `features/`, `cli/server/` (one page per `npm run flask` command), `api/` (one page per
  request, with `api:` in its frontmatter; the base URL is in `docs.json`) and `mcp/` (one page per tool)
- **Dashboard**: `dashboard/`: overview, install, first-time setup, one page per panel, contributing, troubleshooting
- **CLI Client**: `client/` (guides) and `cli/` (one page per `flask` command)
- **Cookbook**: `cookbook/`, one recipe per page

## Screenshots

Each place a screenshot belongs has a comment saying what it should show:

```bash
grep -rn "Screenshot:" --include=*.mdx .
```

Replace the comment with `<Frame><img src="/images/<name>.png" alt="..." /></Frame>` and put the image in `images/`.

Pushing to `main` publishes the site. The writing rules are in [`AGENTS.md`](AGENTS.md); read them before you change a page.

## Licence

[MIT](LICENSE). It does not cover the names and logos of OpenFlask and Embleo.
