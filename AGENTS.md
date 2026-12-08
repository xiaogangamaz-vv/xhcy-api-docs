> Project instructions for the XHCY AI docs portal. Keep them aligned with `docs.json` and `openapi/openapi.json`.
> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is the XHCY AI（星火产业）API documentation site, built on [Mintlify](https://mintlify.com)
- Chinese is the default language. English pages live under `en/` with the same filenames
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- The API reference is generated from `openapi/openapi.json`
- Production API origin: `https://ai.xhcyai.org`
- OpenAI-compatible base URL: `https://ai.xhcyai.org/v1`
- Gemini generateContent base path: `https://ai.xhcyai.org/v1beta` (not under `/v1`)
- Docs host: `https://docs.xhcyai.org` (custom domain is configured in the Mintlify dashboard, not with DNS records in this repo)
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Product name: XHCY AI. Chinese brand name: 星火产业
- 控制台 / console and 模型广场 / model plaza: `https://ai.xhcyai.org`
- API key: a Bearer token created in the console. Write it as `Authorization: Bearer <API_KEY>`
- Model ID: a public ID copied from the model plaza. Examples use the placeholder `your-model-id`
- This repository is the docs portal. Do not describe it as the commercial site's `/docs` page

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Do not add pricing tables, plan matrices, or unit prices. Link to `https://ai.xhcyai.org`
- Do not document secrets, upstream provider names, or channel routing
- Do not claim the commercial site path `/docs`
- Examples are copyable only. Keep `api.playground.display` set to `simple`
- Do not put DNS records for `docs.xhcyai.org` in this repository
- Mark unfinished parameter tables with a TODO comment. Do not invent fields to fill the gap
