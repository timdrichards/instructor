# instructor

Course distribution and management tools for the dev container.

## Installation

```bash
plugin install <repository-url>
```

## Commands

| Command | Description |
|---------|-------------|
| `instructor release <version>` | Build a distribution zip and publish it as a GitHub Release |
| `instructor help` | Show usage |

## instructor release

Builds a zip from the current git HEAD using `git archive` (which respects
`export-ignore` rules in `.gitattributes`) and publishes it as a GitHub
Release with the zip attached as a downloadable asset.

```bash
instructor release v1.0
instructor release v1.1 --notes "Fixed postgres config"
instructor release v2026-01-15 --title "Spring 2026 — Week 1 Starter"
instructor release v2.0 --draft
```

**Options:**

| Option | Description |
|--------|-------------|
| `--title <title>` | Release title (default: `<repo> <version>`) |
| `--notes <notes>` | Release notes (default: `"Distribution release <version>."`) |
| `--draft` | Create as a draft — not visible to students until you publish it |

**Requires:** `gh auth login` on the host (or `GH_TOKEN` set as an environment variable on Windows).
