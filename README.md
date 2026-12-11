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
- `introduction.mdx`, `quickstart.mdx`, `concepts.mdx`: getting started
- `install/`: on your machine, with your coding agent, for a team (Docker; Kubernetes, AWS and Google Cloud planned), upgrades
- `features/`: one page per feature: what it is, when to use it, how to use it
- `dashboard/`: one page per dashboard tab
- `use-cases/`: the appendix, one page per use case on the website
- `integrations/`: one page per connection; planned ones are empty and tagged "Planned"
- `config/`: every configuration file and environment variable, and scaling
- `reference/`: the `flask` command, server commands, MCP tools, REST API, outcomes, troubleshooting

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
