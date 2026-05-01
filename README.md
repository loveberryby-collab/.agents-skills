# Agent Skills

Agent skills for Devin, sourced from [anthropics/skills](https://github.com/anthropics/skills).

Skills are `SKILL.md` files placed in `.agents/skills/<skill-name>/` that Devin automatically discovers and uses.

## Available Skills

| Skill | Description |
|-------|-------------|
| algorithmic-art | Generate algorithmic art using p5.js |
| brand-guidelines | Apply brand colors and typography |
| canvas-design | Create visual art in .png and .pdf |
| claude-api | Build and debug Claude API / Anthropic SDK apps |
| doc-coauthoring | Structured workflow for co-authoring documentation |
| docx | Create, read, edit Word documents (.docx) |
| frontend-design | Create production-grade frontend interfaces |
| internal-comms | Write internal communications |
| mcp-builder | Create MCP servers for LLM integrations |
| pdf | Work with PDF files (create, read, merge, split, etc.) |
| pptx | Create and edit PowerPoint presentations |
| skill-creator | Create, modify, and measure skills |
| slack-gif-creator | Create animated GIFs for Slack |
| theme-factory | Style artifacts with themes |
| web-artifacts-builder | Create multi-component HTML artifacts |
| webapp-testing | Test web applications using Playwright |
| xlsx | Work with spreadsheet files (.xlsx, .csv) |

## Usage

Devin automatically discovers skills. Invoke explicitly with:

```
@skills:webapp-testing
@skills:pdf
@skills:deploy staging
```

## Source

[anthropics/skills](https://github.com/anthropics/skills) (Apache 2.0 / source-available)
