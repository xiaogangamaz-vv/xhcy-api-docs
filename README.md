# XHCY AI API docs

Documentation site for the XHCY AI（星火产业）commercial API. The production base URL is `https://ai.xhcyai.org/v1`. The planned public host is `docs.xhcyai.org`.

Chinese pages live at the repository root and are the default language. English pages mirror the same filenames under `en/`. Prices stay on the [model plaza](https://ai.xhcyai.org). This repository does not contain DNS records.

The wordmarks at `logo/light.svg` and `logo/dark.svg`, and `favicon.svg`, are placeholders. Replace them with brand files when those assets are ready. Keep the same paths unless you also update `docs.json`.

## Local preview

Install the Mintlify CLI, then start the preview from this directory (the directory that contains `docs.json`):

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000`.

Check the config and internal links before you push:

```bash
mint validate
mint broken-links
```

## Layout

| Path | What it is |
| --- | --- |
| `docs.json` | Site name, theme, languages, navbar, playground, navigation |
| `index.mdx`, `quickstart/`, `guides/` | Chinese guides |
| `en/` | English pages with the same relative paths |
| `openapi/openapi.json` | OpenAPI 3.1 scaffold used to generate the API reference |

API reference URLs use the operation ID. For example, `createChatCompletion` is `/api-reference/chat/create-chat-completion` in Chinese and `/en/api-reference/chat/create-chat-completion` in English. Keep published `operationId` values stable when you replace the scaffold spec. The playground is `simple`: readers can copy examples, and there is no request builder.

Generated reference pages for both languages come from this one spec, so operation titles are bilingual strings in the spec. Guides are written per language.

## Deploy

Connect the GitHub repository in the Mintlify dashboard and let Git sync publish the default branch. Pushes to that branch update the hosted docs.

Add the custom domain `docs.xhcyai.org` in the Mintlify dashboard when you are ready. Do not add DNS records to this repository. The domain is not live until that dashboard step and the DNS change are done outside this repo.

## What not to document here

- Prices, plans, or pricing tables. Link to `https://ai.xhcyai.org`.
- Secrets, upstream provider names, or channel routing.
- The commercial site's existing `/docs` page. This repository is a separate portal.
