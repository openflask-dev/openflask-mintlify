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
- `introduction.mdx`, `quickstart.mdx`, `how-it-works.mdx`, `use-cases.mdx`: getting started
- `install/`: running locally, deploying for a team, GitHub, sign-in, upgrades
- `usage/`: starting work, the client, your own agent, local runs, follow-ups, merge, streams, schedules, the dashboard
- `config/`: the `.flask/` configuration, one page per kind
- `reference/`: CLI, MCP tools, REST API, environment variables, integrations

Pushing to `main` publishes the site.
