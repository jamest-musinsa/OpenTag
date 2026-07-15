# OpenTag — setup & configuration

Everything beyond the [quick start](./README.md#quick-start): the full Slack app walkthrough,
the complete environment reference, wiring up Linear / Notion / inline charts, choosing the
model (Claude via the Anthropic API, or OpenAI), slash commands, tests, and how the pieces fit
together.

- [How it fits together](#how-it-fits-together)
- [Running it](#running-it) — monorepo today, standalone soon
- [1. Create a Slack app](#1-create-a-slack-app)
- [2. Environment variables](#2-environment-variables)
- [3. Integrations](#3-integrations) — Linear, Notion, charts
- [Slash commands](#slash-commands)
- [Files → charts, diagrams & tables](#files--charts-diagrams--tables)
- [Tests](#tests)

## How it fits together

```
Slack ──────────────────────────────────@mention──▶  bot (app/)  ──AG-UI──▶  runtime (runtime.ts)
                                                          │  BuiltInAgent (LLM)
                                                          ├── Linear  MCP  (hosted)
                                                          └── Notion  MCP  (sidecar)
```

Three moving parts: the **chat-platform app(s)** in `app/`, the **agent** (`runtime.ts`), and —
if you use Notion — a small **Notion MCP sidecar**. The bot speaks to the agent over
[AG-UI](https://docs.ag-ui.com); the agent is one CopilotKit `BuiltInAgent` (an LLM plus
optional MCP tools — no Python, no LangGraph).

| Concept                                                              | Where                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `createBot({ adapters, agent, tools, context, commands })`           | [`app/index.ts`](./app/index.ts)                                   |
| Adapter wiring (Slack, secret-gated)                                 | [`app/index.ts`](./app/index.ts)                                   |
| `read_thread` — grounds the agent in the real conversation           | [`app/tools/read-thread.ts`](./app/tools/read-thread.ts)           |
| Render-tools + JSX components (issue card/list, Notion pages)        | [`app/tools/render-tools.tsx`](./app/tools/render-tools.tsx), [`app/components/`](./app/components/) |
| Chart / diagram / table rendering (Playwright → PNG)                 | [`app/tools/render-chart.tsx`](./app/tools/render-chart.tsx), `render-diagram.tsx`, `render-table.tsx`, [`app/render/`](./app/render/) |
| Status / incident / links showcase cards                             | [`app/tools/showcase-tools.tsx`](./app/tools/showcase-tools.tsx), [`app/components/_status.ts`](./app/components/_status.ts) |
| Blocking **human-in-the-loop** gate (`confirm_write`)                | [`app/human-in-the-loop/confirm-write.tsx`](./app/human-in-the-loop/confirm-write.tsx) |
| Slash commands (`/agent`, `/triage`)                                 | [`app/commands/index.ts`](./app/commands/index.ts)                 |
| The agent backend — one `BuiltInAgent` (LLM + Linear/Notion MCP)     | [`runtime.ts`](./runtime.ts)                                       |

- **`app/`** is the platform-agnostic bot. **This is the directory you copy to start your own bot.**
- **`runtime.ts`** is the agent backend, served over AG-UI.
- **`e2e/`** holds live test harnesses (the Slack harness is being migrated to the new
  `createBot` API and doesn't run against this code as-is).

It's built on:

- **[`@copilotkit/bot`](https://github.com/CopilotKit/CopilotKit/tree/main/packages/bot)** — the platform-agnostic bot engine.
- **[`@copilotkit/bot-slack`](https://github.com/CopilotKit/CopilotKit/tree/main/packages/bot-slack)** — the Slack platform adapter.
- **[`@copilotkit/bot-ui`](https://github.com/CopilotKit/CopilotKit/tree/main/packages/bot-ui)** — a cross-platform JSX vocabulary for rich messages (Block Kit on Slack).
- **[`@copilotkit/runtime`](https://github.com/CopilotKit/CopilotKit/tree/main/packages/runtime)** — the AG-UI agent backend.

## Running it

Install, then run the three processes via this repo's scripts:

```bash
pnpm install           # or npm install
pnpm notion-mcp        # terminal 1 — only if using Notion
pnpm runtime           # terminal 2 — the agent backend on :8200
pnpm dev               # terminal 3 — the bot
```

The chart/diagram renderers need a Chromium binary: `npx playwright install chromium`.

> **Package versions are pinned to what's actually published.** This repo depends on the
> published `@copilotkit/bot@0.0.x` / `bot-slack@0.0.x` / `bot-ui@0.0.x` set. The upstream
> showcase also ships Discord/Telegram/WhatsApp adapters, a Redis store, an ephemeral
> `/preview` command, and a `/file-issue` modal — those need `@copilotkit/bot-*@0.1.x`
> packages that aren't on npm yet, so they're trimmed here until they publish.

## 1. Create a Slack app

1. Go to <https://api.slack.com/apps?new_app=1> → **From a manifest** → paste
   [`slack-app-manifest.yaml`](./slack-app-manifest.yaml). The manifest declares both slash
   commands, the assistant pane, the `users:read.email` scope, and **Socket Mode** (so the bot
   connects outbound — no public URL needed).
2. **OAuth & Permissions** → **Install to Workspace** → copy the `xoxb-` **Bot User OAuth
   Token** → this is your `SLACK_BOT_TOKEN`.
3. **Basic Information → App-Level Tokens** → generate one with the `connections:write` scope →
   copy the `xapp-` token → this is your `SLACK_APP_TOKEN`.

## 2. Environment variables

Copy the template and fill in the integrations you want — the agent wires up whichever data
sources have credentials.

```bash
cp .env.example .env
```

| Variable | What it's for |
| --- | --- |
| `SLACK_BOT_TOKEN` / `SLACK_APP_TOKEN` | Run on Slack (see [step 1](#1-create-a-slack-app)). |
| `ANTHROPIC_API_KEY` | The model (Claude). Or set `OPENAI_API_KEY` for OpenAI models. |
| `AGENT_MODEL` | `provider/model` override: `anthropic/claude-opus-4-8`, `openai/gpt-5.5`, or `local/<model>` (see [open-source models](#open-source--self-hosted-models)). Without it, `ANTHROPIC_API_KEY` → Claude, otherwise OpenAI. |
| `LOCAL_LLM_BASE_URL` / `LOCAL_LLM_API_KEY` | OpenAI-compatible endpoint for `local/…` models. Defaults to Ollama (`http://localhost:11434/v1`); key optional. |
| `LINEAR_API_KEY` / `LINEAR_TEAM_KEY` | Wire up Linear (linear.app → Settings → API → Personal API keys). |
| `NOTION_TOKEN` / `NOTION_MCP_AUTH_TOKEN` | Wire up Notion (see [Notion](#notion)). |
| `AGENT_URL` | Where the bot POSTs (defaults to the local runtime: `…/agent/triage/run`). |

Every integration is independent — set only what you need. The full annotated list is in
[`.env.example`](./.env.example).

## 3. Integrations

### Linear

The hosted Linear MCP accepts a raw API key as a bearer token (no OAuth dance). Create one at
**linear.app → Settings → API → Personal API keys**, set `LINEAR_API_KEY`, and optionally
`LINEAR_TEAM_KEY` (the default team to file/query against). Leave `LINEAR_API_KEY` blank to run
without Linear. With it set, the agent can:

- **Query Linear** — _"what's open in CPK this cycle?"_ → renders the issues as a rich card.
- **File a Linear issue** — _"file this thread as a bug"_ → drafts it, asks you to **confirm**, then creates it.

### Notion

Notion runs as a small **Streamable-HTTP sidecar** wrapping the official
[`@notionhq/notion-mcp-server`](https://www.npmjs.com/package/@notionhq/notion-mcp-server). Start
it with `pnpm notion-mcp` (or `npm run notion-mcp`).

- `NOTION_TOKEN` — the Notion integration secret the sidecar uses to call the Notion API
  (notion.so → Settings → Connections → develop integrations).
- `NOTION_MCP_AUTH_TOKEN` — a bearer the sidecar requires on its HTTP transport; pick any strong
  string and set the same value here and when starting the sidecar. Leave it blank to run without
  Notion.

With it set, the agent can **find pages** (_"find the runbook for the auth outage"_) and
**write a postmortem** (_"write this thread up as a Notion doc"_ → reads, summarizes,
**confirms**, then creates the page).

### The human-in-the-loop write gate

Every write — Linear or Notion — goes through a blocking **`confirm_write`** gate: the agent must
call that tool and wait for a **Create / Cancel** click before it performs the write. See
[`app/human-in-the-loop/confirm-write.tsx`](./app/human-in-the-loop/confirm-write.tsx).

### Open-source / self-hosted models

`AGENT_MODEL=local/<model>` (alias `ollama/<model>`) runs the agent on an **open-source model**
served by any OpenAI-compatible server — [Ollama](https://ollama.com), vLLM, LM Studio, LiteLLM,
OpenRouter. The runtime talks to it over the standard Chat Completions API:

```bash
# Ollama (default endpoint http://localhost:11434/v1)
ollama pull qwen3:32b
AGENT_MODEL=ollama/qwen3:32b

# vLLM
AGENT_MODEL=local/Qwen/Qwen3-32B
LOCAL_LLM_BASE_URL=http://localhost:8000/v1

# OpenRouter (hosted open-source models)
AGENT_MODEL=local/meta-llama/llama-3.3-70b-instruct
LOCAL_LLM_BASE_URL=https://openrouter.ai/api/v1
LOCAL_LLM_API_KEY=sk-or-...
```

Two things to know:

- **Pick a model that's strong at tool calling.** The agent does everything through tools
  (rendering cards, the confirm-write gate, Linear/Notion MCP), so a model with weak function
  calling will produce plain-text answers instead of cards, or skip the approval gate. Models in
  the `qwen3` / `llama3.3-70b` / `gpt-oss-120b` class work well; small (<7B) models struggle.
- **No hosted web search.** Web search is a provider-hosted tool on the Anthropic/OpenAI paths;
  local servers don't have one, so the bot skips that tool (everything else works).

### Charts, diagrams & tables

The chart/diagram libraries load from a CDN into a **local** headless browser (override
`CHART_JS_URL` / `MERMAID_URL`) — your data is rendered locally and never sent to a rendering
service. Requires a Chromium binary: `npx playwright install chromium`.

## Slash commands

Two app-owned commands, registered via `createBot({ commands })`
([`app/commands/index.ts`](./app/commands/index.ts)):

- **`/agent <text>`** — a mention-free entry point; runs the agent with the command text.
- **`/triage [note]`** — summarizes the conversation and proposes issues to file.

On Slack, both must be declared under **Slash Commands** — the manifest already does this.

## Files → charts, diagrams & tables

Upload a file and the bot analyzes it: images and **PDFs** go straight to the model; CSV/JSON/text
are decoded and handed over as text. Then ask it to visualize:

> chart revenue by month · diagram this incident flow · show it as a table

> **PDFs and images need a vision/document-capable model.** The defaults
> (`anthropic/claude-opus-4-8`, `openai/gpt-5.5`) read both natively.

## Tests

```bash
npm test               # unit: read_thread, render tools, components, confirm_write, commands
npm run check-types    # tsc --noEmit
```

The live-Slack e2e harness (`npm run e2e`) is being migrated to the new `createBot` API and
doesn't run against this code as-is.
