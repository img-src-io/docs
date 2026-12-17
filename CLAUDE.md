# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Mintlify documentation site for [img-src](https://img-src.io), deployed at [docs.img-src.io](https://docs.img-src.io). This is a standalone repository; the main img-src repository clones it as `docs/` next to `api/`. See that repository's `CLAUDE.md` for full project context.

## Commands

```bash
# Install the Mintlify CLI (one-time). The npm package is `mint`; `mintlify` is the legacy package.
# It needs Node 20.17 or later and does not support Node 25.
npm i -g mint

# Start local dev server (http://localhost:3000)
mint dev

# Check content, navigation, docs.json and the OpenAPI spec, then run a strict build
mint validate

# Check internal links in .mdx and .md files (it does not read openapi.json)
mint broken-links
```

Every push to `main` deploys to docs.img-src.io. No CI runs on pull requests: the only check is Mintlify's deployment, which reports skipped. Run `mint validate` and `mint broken-links` before you merge. Merged branches stay on origin, so delete them yourself.

## Architecture

### Configuration

- **`docs.json`** — Mintlify configuration: navigation structure, theme colors, navbar, footer, and the `api` block: `api.openapi` (spec path), `api.mdx.server` (base URL) and `api.mdx.auth` (bearer). Mintlify's schema rejects a top-level `openapi` key and `api.baseUrl`/`api.auth`, which are the old `mint.json` layout. With a top-level `openapi` key, `mint validate` fails with `Error validating OpenAPI file /docs.json`: it checks `docs.json` itself as an OpenAPI file.
- **`api-reference/openapi.json`** — OpenAPI 3.1.0 spec of the public API. Do not edit it by hand. It is generated from the main repository's `api/openapi.json` by `cd api && pnpm export:openapi:public`, which drops internal, admin and webhook routes (this repository is public), rewrites `:id` path segments to `{id}` and keeps only the production server. The API reference pages use `api: METHOD /path` frontmatter, which Mintlify treats as a page without a spec: it prepends `api.mdx.server` to the path and does not read parameters or responses from `openapi.json`. Keep each page's method and path equal to a path in the spec anyway, so the pages can switch to `openapi: METHOD /path` frontmatter, which does render from the spec.

### Content Structure

All content pages are `.mdx` (Markdown + JSX).

| Directory | Purpose |
|-----------|---------|
| Root (`*.mdx`) | Landing pages: `introduction.mdx`, `quickstart.mdx` |
| `api-reference/` | API endpoint docs organized by resource (`images/`, `settings/`, `presets/`, `usage/`) |
| `guides/` | How-to guides: authentication, image-transformation, presets |
| `sdk/` | SDK docs per language: TypeScript, Python, Go, Rust |
| `examples/` | Framework integration examples: React, Next.js, HTML, Go, Rust |

### Navigation

Two tabs defined in `docs.json`:
1. **Documentation** — Getting Started, Guides, SDKs, Examples
2. **API Reference** — Overview, Images, Settings, Presets (Pro), Usage

Adding or reordering pages requires updating the `navigation.tabs` array in `docs.json`.

## Content Conventions

### Page Frontmatter

Every `.mdx` file starts with:
```mdx
---
title: "Page Title"
description: "Brief description for SEO"
---
```

Mintlify renders `title` as the page heading, so do not start the body with a `# Page Title` heading. `mint validate` warns about it (`duplicate-h1`).

API reference pages additionally include:
```mdx
---
api: "METHOD /api/v1/endpoint"
---
```

### Mintlify Components Used

- `<CodeGroup>` — Multi-language code examples (cURL, TypeScript, Python, Go, Rust)
- `<CardGroup cols={2}>` / `<Card>` — Feature cards with icons and links
- `<Info>`, `<Warning>`, `<Tip>`, `<Note>` — Callout blocks
- `<AccordionGroup>` / `<Accordion>` — Expandable sections
- `<RequestExample>` / `<ResponseExample>` — API request/response pairs
- `<Tooltip tip="..." cta="..." href="...">text</Tooltip>` — Inline tooltips with optional CTA link

### Browser Compatibility Warnings

For features with limited browser support (e.g., JXL format), use inline `<Tooltip>` components instead of `<Warning>` blocks to avoid disrupting reading flow:

```mdx
| **JXL** <Tooltip tip="Very limited browser support (~12%)..." cta="Check browser support" href="https://caniuse.com/jpegxl">(?)</Tooltip> | `.jxl` | Next-gen compression |
```

- Place tooltips inline with the feature name in tables
- Use "(?)" as the tooltip trigger text
- Link to caniuse.com for detailed compatibility data

### Multi-Language Pattern

SDK and example pages consistently show code in all supported languages. When adding new examples, provide snippets for TypeScript, Python, Go, and Rust (in that order).

### Pro Features

Features restricted to Pro plan are marked with "(Pro)" in navigation group names and called out with `<Info>` blocks in content.
