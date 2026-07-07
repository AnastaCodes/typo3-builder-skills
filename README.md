# typo3-builder-skills

**Agent skills that teach Claude Code to build TYPO3 sites.**

Working with TYPO3 through an AI agent fails in predictable ways: invented field
names, records written to the wrong page, translations created as unlinked
duplicates. These skills encode the workflow rules that prevent exactly that —
distilled from day-to-day agency work on real TYPO3 13 sites.

## Skills

| Skill | What it covers |
|---|---|
| [typo3-mcp-workflow](skills/typo3-mcp-workflow.md) | Hard rules for every TYPO3 MCP call: schema-first writes, `pid` vs `uid`, workspace publishing, translations via `action="translate"`, error decoding, per-project site maps |
| [t3sbootstrap](skills/t3sbootstrap.md) | Element vocabulary for TYPO3 + t3sbootstrap content generation: allowed CTypes, Bootstrap-5-only utility rules, FlexForm value patterns, section layout conventions |

## Usage

Copy the skills into your Claude Code setup — either globally or per project:

```bash
# global
cp skills/*.md ~/.claude/skills/

# or per project
cp skills/*.md your-project/.claude/skills/
```

Claude Code picks them up automatically; each skill declares in its frontmatter
when it should be used (before any TYPO3 MCP tool call / before generating
t3sbootstrap content).

The skills assume a TYPO3 instance exposed through an MCP server with tools like
`ListTables`, `GetTableSchema`, `ReadTable`, `WriteTable`, `GetPageTree`.

## Status

Early stage and actively maintained — more skills (content patterns, extension
scaffolding, deployment) are on the way. Issues and suggestions welcome.

## License & scope

Personal project by [Anasta Goncharova](https://github.com/AnastaCodes).
Contains general workflow knowledge only — no client code, credentials, or
project-specific data.
