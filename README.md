# /copy — Copilot CLI Skill

A skill for [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli/) that copies the most recent substantive response to your macOS clipboard.

## What It Does

When you type `/copy`, it takes the last meaningful Copilot response, strips markdown formatting, and pipes clean plain text to your clipboard via `pbcopy`.

## Installation

Copy `SKILL.md` into your Copilot skills directory:

```bash
mkdir -p ~/.copilot/skills/copy
cp SKILL.md ~/.copilot/skills/copy/SKILL.md
```

## Usage

In any Copilot CLI session, just type:

```
/copy
```

## Requirements

- macOS (uses `pbcopy`)
- GitHub Copilot CLI

## License

MIT

## Author

Tim Schwarz ([@schwarztim](https://github.com/schwarztim))
