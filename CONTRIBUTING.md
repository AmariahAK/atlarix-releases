# Contributing

Atlarix is proprietary software by Norah Labs. This repository holds its releases, release
notes, live config and docs. It does not take code contributions, so pull requests are
closed without review.

## Bug reports and ideas

- **[Issues](https://github.com/AmariahAK/atlarix-releases/issues)**: bug reports. The
  most useful ones name your OS and the Atlarix version from Settings → About.
- **[Discussions](https://github.com/AmariahAK/atlarix-releases/discussions)**: ideas,
  questions and feedback.

Security vulnerabilities do **not** go in Issues. See the
[security policy](docs/SECURITY.md).

## Skills for your own project

A skill is a markdown file in your repository, under `.atlarix/skills/`, that teaches
Atlarix a repeatable job: a release checklist, a review rubric, the way your team writes
migrations. Atlarix sees each skill's name and description on every turn and reads the
whole file only when that job comes up, so a workspace can hold as many as it likes
without them costing prompt space.

Write one yourself, or ask Atlarix to write it, and commit it with your project docs.
Everyone working in the repo then gets the same behaviour. There is no central list to
publish skills to.

## MCP servers

The Atlarix MCP marketplace is the
[official MCP Registry](https://registry.modelcontextprotocol.io). To list a server, publish
it to that registry; Atlarix picks it up within the hour.
