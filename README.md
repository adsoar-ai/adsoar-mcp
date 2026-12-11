# ADSoar Competitor Ads MCP

[![ADSoar MCP connector](https://glama.ai/mcp/connectors/io.github.adsoar-ai/adsoar-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.adsoar-ai/adsoar-mcp)

A hosted, remote Model Context Protocol (MCP) server for researching competitors' public ads inside **Claude**, the **Codex desktop app**, **Claude Code**, **Codex CLI**, **Cursor**, and other remote MCP clients.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://adsoar.ai/mcp`
- **Website**: [https://adsoar.ai](https://adsoar.ai)
- **Setup Guide**: [https://adsoar.ai/install](https://adsoar.ai/install)
- **Dated Public Examples**: [https://adsoar.ai/examples](https://adsoar.ai/examples)
- **Pricing**: Free plan (`5 ad breakdowns/month`, no credit card) · Paid plans from `$19/mo` · Non-expiring packs from `$29` ([adsoar.ai/pricing](https://adsoar.ai/pricing))
- **Support**: `support@adsoar.ai`

> **Repository scope**: This repository contains connection instructions, real usage examples, and 5 free creative-research prompt templates for the hosted ADSoar MCP server. It contains no server-side code, credentials, or scraping scripts.

---

## What ADSoar Does

ADSoar reads publicly available ad library listings—**Meta Ad Library** and **TikTok's public ad library**, plus **Google Ads Transparency Center** and **LinkedIn Ad Library** where available—so your AI client can:

1. **Rank a competitor's longest-running ads** by observed run time.
2. **Break down each ad** into opening hook type, messaging angle, format, CTA, close variant grouping, spoken-word transcription (videos up to 120 seconds), public EU reach where published, and a direct link to the official library listing.
3. **Remix winning hook structures** (paid plans & one-time packs) into original hooks for your own product without reusing competitor wording, people, or trademarks.

### Official Ad Account MCPs vs. ADSoar

| Need | Use |
|---|---|
| Inspect or report on **your own** Google, Meta, or TikTok ad accounts | Official Google Ads MCP, Meta Ads connectors, or TikTok for Business MCP |
| Research **competitors' public ads** with zero ad-account access | **ADSoar (`https://adsoar.ai/mcp`)** |
| Compare your own account performance against competitor creative patterns | Connect **both** servers in the same Claude or Codex conversation |

ADSoar is an independent third-party service and is not affiliated with or endorsed by Meta, Google, TikTok, LinkedIn, Anthropic, or OpenAI. It **never requests access to your ad accounts**.

---

## Connect in 3 Steps (No API Key, No Local Install)

### Claude Desktop & `claude.ai`
1. Open **Customize** → **Connectors** → **Add custom connector**.
2. Paste the remote MCP endpoint: `https://adsoar.ai/mcp`
3. Sign in with Google on the ADSoar authorization screen and click **Allow**.

### Codex Desktop App
1. Open **Settings** → **MCP servers** → **Add server**.
2. Select **Streamable HTTP** and paste `https://adsoar.ai/mcp`.
3. Click **Authenticate**, sign in with Google, and click **Allow**.

### Claude Code, Codex CLI, Cursor & Other Remote MCP Clients
Register `https://adsoar.ai/mcp` as a remote Streamable HTTP MCP server and complete the Google OAuth flow when prompted.

Test your connection with a simple question:
> *"What ads is Huel running on Meta right now, and which ones have run the longest?"*

---

## 5 Free Prompt Templates

Copy any workflow from the [`prompts/`](./prompts/) directory directly into Claude or Codex:

1. [`prompts/01-longest-running-audit.md`](./prompts/01-longest-running-audit.md) — Rank a competitor's top 10 longest-running ads on Meta & TikTok with hook types and source links.
2. [`prompts/02-cross-platform-hook-teardown.md`](./prompts/02-cross-platform-hook-teardown.md) — Compare one brand's hooks across Meta, TikTok, and Google Ads Transparency Center.
3. [`prompts/03-new-creative-push-30d.md`](./prompts/03-new-creative-push-30d.md) — Separate brand-new launches (1–30 days) from evergreen 90+ day winners.
4. [`prompts/04-structure-only-hook-remix.md`](./prompts/04-structure-only-hook-remix.md) — Turn a long-running ad's rhetorical structure into 5 original hooks for your product (strict zero-copy guardrails).
5. [`prompts/05-b2b-linkedin-google-comparison.md`](./prompts/05-b2b-linkedin-google-comparison.md) — Compare two B2B competitors on LinkedIn & Google while filtering out recruiting posts.

---

## Honest Data Boundaries

- **No actual spend, CPA, or ROAS**: Public ad libraries do not publish spend or conversion metrics for ordinary commercial ads; ADSoar surfaces observed run time and public EU reach where published rather than guessing spend.
- **No raw media downloads**: Every result links directly to its official public library page; ADSoar does not host or offer raw image/video downloads.
- **Video transcription cap**: Spoken-word AI transcription is available for videos up to **120 seconds** (native captions remain usable).

## Legal & Policies

- [Terms of Service](https://adsoar.ai/terms-of-service) · [Privacy Policy](https://adsoar.ai/privacy-policy) · [Refund Policy](https://adsoar.ai/refund) · [DMCA](https://adsoar.ai/dmca) · [Contact](https://adsoar.ai/contact)

## Glama MCP Listing

Browse ADSoar's tool definitions, quality score, and endpoint health on Glama, or test the server in your browser with MCP Inspector:

- **Glama Connector**: [https://glama.ai/mcp/connectors/io.github.adsoar-ai/adsoar-mcp](https://glama.ai/mcp/connectors/io.github.adsoar-ai/adsoar-mcp)
- **Glama Server Page**: [https://glama.ai/mcp/servers/adsoar-ai/adsoar-mcp](https://glama.ai/mcp/servers/adsoar-ai/adsoar-mcp)
