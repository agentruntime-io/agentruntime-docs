# AgentRuntime documentation

User-facing docs for [docs.agentruntime.io](https://docs.agentruntime.io), served by **Portico**, AgentRuntime's own open-source docs engine (code in `Portico/` in the monorepo, repo `agentruntime-io/Portico`). Mintlify no longer serves the site (moved to Portico on 2026-10-31).

## About this project

- MDX pages with YAML frontmatter
- Site config in `docs.json`: navigation, navbar, footer, colors, fonts, logo, favicon, and redirects. Portico reads the same Mintlify-shaped format, so keep content to `docs.json` + MDX.
- Portico-only settings live in `site.yaml` at the repo root (`url`, `githubEditBase`, `openapi.specs`, `support`). The API spec is `openapi/agentruntime.yaml`.
- Static files (images, video) anywhere in this repo are published at the same path, e.g. `images/x.png` is served as `/images/x.png`.
- `style.css` and `.mintignore` were Mintlify-only and are unused by Portico. They are still in the repo; do not rely on them.

### Hosting and deploys

- Hosted on Vercel (project `portico`). The build clones this repo (`CONTENT_GIT_REPO`), so the site always builds from the content in Git.
- The site builds from `main`. A push to any branch calls a Vercel deploy hook that rebuilds production, but only what is on `main` is published: work on `develop` and release with a `develop` → `main` PR. Treat a merge to `main` as a production release and batch doc changes.

### Preview and check locally

From the `Portico/` folder in the monorepo (port 3004):

```bash
CONTENT_ROOT=<path to this repo> npm run dev
CONTENT_ROOT=<path to this repo> npm run validate
```

`validate` checks components, internal links and their `#sections`, visual explainers, and tables split by blank lines. Run it before you push.

### MDX components

Portico supports the Mintlify-style components used across these docs: `Card`, `CardGroup`, `Note`, `Tip`, `Warning`, `Steps`, `Tabs`, `CodeGroup`, `Accordion`, and so on. It also offers home-page components (`Hero`, `Section`, `Band`, `TaskList`/`Task`); see `Portico/DESIGN_SYSTEM.md` before using them. `Explainer` plays a short visual story with tabs that compare outcomes (example: `workflows/human-tasks.mdx`). Use it when readers must see an order of events or why something did not happen.

**MDX gotcha:** a bare `{word}` in prose or in a table is parsed as a JavaScript expression and crashes the page. Wrap API paths like `/team/{id}/task` in backticks.

## Terminology

Use AgentRuntime product terms consistently:

| Term | Usage |
|------|-------|
| **AgentRuntime** | Product name (one word, capital R). Not "Agent Runtime". |
| **Console** | Web UI at console.agentruntime.io |
| **Workspace / tenant** | Top-level org container; prefer **workspace** in user-facing prose |
| **Project** | Isolates workflows; optional scope for agents, connections, and MCP resources |
| **Workflow Studio** | Visual workflow editor |
| **Command Center** | Human task and run inbox |
| **MCP instance** | Installed tool server in the workspace (optionally project-scoped) |
| **Connection** | Saved integration credentials |
| **Run** | Single workflow execution |
| **Draft** | The editable copy of a workflow, as the Console shows it (chip **Draft**, tab **Draft revisions**, the **Runs** choice **Draft**). The API and the Platform MCP call it **Live**; say "the draft (called Live in the API)" when a page covers both. Not "in production". |
| **Published version** | A frozen, numbered copy of the draft. **Last published** is the newest one. |
| **Copilot** | The built-in agent in every workspace; modes Ask and Act |
| **PAT** | Personal access token for API access |

### Roles

Use exact role slugs when documenting permissions:

- `tenant_admin`
- `project_admin`
- `project_contributor`
- `project_viewer`

Do not use generic Admin/Member/Viewer labels.

## Style preferences

- Active voice, second person ("you")
- Sentence case for headings
- Bold for UI elements: Click **Workflow Studio**
- Code formatting for paths, commands, API paths, and adapter slugs
- Link to the real Console (`https://console.agentruntime.io`) and API (`https://api.agentruntime.io`)

## Content boundaries

**Document:**

- Console workflows, integrations, billing, and API usage
- Real connector catalog (Go adapters in `connectors/GO_CONNECTORS.md`)
- Actual auth methods (email, Google OAuth, PATs)

**Do not document:**

- Internal service URLs (control-service, agentruntime engine direct)
- Sysadmin operator tools
- Features behind prod feature flags unless marked as preview/beta

When adding connector docs, verify the adapter exists in `connectors/GO_CONNECTORS.md` before listing it.

## Localized content

Portico serves English at unprefixed URLs (`/platform/quickstart`) and translations under locale prefixes (`/es/platform/quickstart`).

Place translated MDX beside the English tree using this convention:

```
i18n/
  es/
    index.mdx
    introduction/what-is-agentruntime.mdx
    platform/quickstart.mdx
  fr/
    ...
```

- Mirror the English page path: `platform/quickstart.mdx` → `i18n/es/platform/quickstart.mdx`
- Keep the same frontmatter keys (`title`, `description`, `sidebarTitle`)
- If a translation is missing, Portico falls back to English and shows a banner

## Doc structure

```
introduction/     Product overview
platform/           Workspace setup, settings, members, roles, billing, multi-product billing, analytics, security, referrals, feature availability, troubleshooting
workflows/          Studio, Command Center, step types, runs, patterns, human tasks, JSON cookbook
integrations/       Integration setup (connections, MCP, custom MCP, auth, triggers, catalog index)
connectors/         One MDX per MCP adapter slug (40 Go connectors)
databases/          Databases: overview, quick start, Console tour
storage/            Storage: overview, API
devices/            Boards and computers: quick starts, commands, events, provisioning, firmware
secrets/            Secrets page, use in scripts and CI
cli/                Command-line tool: overview, commands
guides/             End-to-end multi-connector workflow recipes (index + 5 tutorials)
ai/                 LLM providers, Copilot, chat, memory (mark preview if Console UI flag off)
api/                REST overview, authentication, examples, reference, Platform MCP
```

### Platform MCP authoring skills (canonical)

Plain Markdown under **`platform-mcp-skills/`** (not docs pages: Portico only publishes `.mdx` files, so these are not rendered on the site). External agents fetch via **raw GitHub**:

`https://raw.githubusercontent.com/agentruntime-io/agentruntime-docs/main/platform-mcp-skills/...`

- Edit skills here first; push `main` on this repo.
- Index page: `api/platform-mcp-authoring-skills.mdx`
- Monorepo: link from `docs/` only — do not duplicate skill trees under platform-mcp or `.cursor/skills/`. After schema changes under `platform-mcp-skills/schemas/`, sync embed JSON in platform-mcp `tools/` (see monorepo `docs/mcp/PLATFORM_MCP_SKILLS_PUBLIC_HOSTING.md`).

## Connector guides

Published pages live in `connectors/{adapter-slug}.mdx` and are **hand-maintained**.

When adding or updating tools in code:

1. From `connectors/go-connectors/`, generate a **staging draft** (gitignored):

   ```bash
   go run ./cmd/connector-doc -connector linkedin-connector -format mdx
   go run ./cmd/connector-doc -all -format mdx
   ```

   Output: `agentruntime-docs/.generated/connectors/{slug}.mdx`

2. Copy tools, config keys, and field tables from the draft into the published page — rewrite setup/auth prose for users.
3. Never publish `.generated/` — it is reference only. Portico skips dot-folders, so keep it that way.
4. Add new slugs to `integrations/connector-catalog.mdx` and `docs.json` Connectors group.
5. Keep **integration setup** docs free of per-connector tool tables — link to the connector page instead.

### Connector page template

Every published `connectors/{slug}.mdx` page uses the **same section order** so pages feel consistent in the sidebar and on screen. Do not skip sections — use a short `<Note>` when a section does not apply (e.g. no config keys).

| Section | Purpose |
|---------|---------|
| Frontmatter `title` / `description` | `title`: `{Name} connector`. `description`: one-line value prop, not "MCP connector — tool X". |
| Intro (no heading) | What the service is and why automate it in AgentRuntime (2–3 sentences). |
| `## Prerequisites` | Accounts, API access, roles, network — bullets only. |
| `## Connect in AgentRuntime` | `<Steps>` using real Console labels: **Connections** (**Add from template**: **Sign in** on the Google row, **Connect** on other rows), **MCP** (**Add connectors**, then **Add to workspace**), **Instance config** (wire connection, **active** profile). Smoke-test with an `mcp` step — not "Validate bindings". |
| `## What you can build` | 3–4 **concrete workflow ideas** with bold titles and one sentence each. Tie to real tools. |
| `## Tools` | Table from staging draft or connector README. Group with `###` subheadings if more than ~15 tools. |
| `## Example` | One `mcp` JSON block showing a realistic step. |
| `## Configuration` | Config keys table when the adapter has required settings beyond the connection. |
| `## Troubleshooting` | Small table (2–4 rows). Omit only if nothing useful to say. |
| `## Related` | Always link: [Integrations quickstart](/integrations/quickstart), [Connector catalog](/integrations/connector-catalog), [Troubleshooting](/platform/troubleshooting). Add one contextual link (e.g. [Google Workspace](/integrations/google-workspace) for Google adapters). |

**Google Workspace adapters** (`gmail`, `google-*`): prerequisites must reference [Google Workspace setup](/integrations/google-workspace). Connection steps are shorter — OAuth is shared; each page focuses on **use cases** for that product.

**Stubs** (`slack` with no tools yet): keep the same structure; add `<Warning>` or `<Note>` under Tools explaining preview/limited status.

Never copy staging draft prose verbatim — rewrite for users. Staging lives in `.generated/connectors/` only.

### End-to-end guides

Full multi-connector recipes live in `guides/`. Each guide includes:

- Outcome diagram (mermaid), prerequisites, connectors table
- Console build steps and copy-paste step JSON
- Variations and links to connector pages

Add new guides to `docs.json` **Guides** group and link from `guides/overview.mdx` and `integrations/connector-catalog.mdx` **Common patterns** table.
