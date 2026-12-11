# OpenFlask documentation

The documentation site for OpenFlask, built with [Mintlify](https://mintlify.com) and published at
https://openflask.mintlify.app.

## Preview locally

```bash
npx mint dev            # http://localhost:3000
npx mint broken-links   # check links before pushing
```

## Layout

- `docs.json`: site settings and navigation
- `introduction.mdx`, `quickstart.mdx`, `concepts.mdx`: getting started (the Quickstart is the one local install page)
- `team/decide.mdx`: what a team lead needs to decide
- `dashboard.mdx`: the dashboard, on one page
- `outcomes.mdx`, `troubleshooting.mdx`, `faq.mdx`: help
- `install/`: with your coding agent, for a team (Docker; Kubernetes, AWS and Google Cloud planned), upgrades
- `features/`: one page per feature: what it is, when to use it, how to use it
- `use-cases/`: the Use cases tab, one page per use case on the website; `see-use-cases.mdx` links to it from Documentation
- `integrations/`: one page per connection; planned ones are empty and tagged "Planned"
- `config/`: every configuration file and environment variable, and scaling
- `cli/`: the CLI tab: one page per `flask` command; `cli/server/`, one per server command
- `mcp/`: the MCP tab: one page per tool
- `api/`: the API tab: one page per request, with `api:` in its frontmatter; the base URL is in `docs.json`

Every command, tool and request was checked against the code (`faber`, `faber-client`) under its current name.

## Screenshots

Each place a screenshot belongs has a comment saying what it should show:

```bash
grep -rn "Screenshot:" --include=*.mdx .
```

Replace the comment with `<Frame><img src="/images/<name>.png" alt="..." /></Frame>` and put the image in `images/`.

## Planned pages

Pages for what is not built yet have `tag: "Planned"` and a comment saying what to write. Remove the tag when the
page is written.

Pushing to `main` publishes the site.
