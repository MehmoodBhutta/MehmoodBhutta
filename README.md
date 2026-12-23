<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0b0d,50:0f172a,100:0a0b0d&height=200&section=header&text=Mehmood%20Jamal%20Bhutta&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=n8n%20%C2%B7%20Python%20%C2%B7%20LLM%20automation&descAlignY=58&descSize=18&animation=fadeIn"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3500&pause=1200&color=22C55E&center=true&vCenter=true&width=620&lines=Production+n8n+workflows;LLM+classification+pipelines;MCP+servers;Automation+that+survives+production)](https://github.com/MehmoodBhutta)

<p align="center">
  <a href="https://linkedin.com/in/mehmood-jb"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:mehmoodjbhutta@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/MehmoodBhutta"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

---

## About
AI engineer with nearly 3 years of production experience building AI products and automation for an Answer Engine Optimization (AEO / GEO / AI visibility) team. Kept 10+ production n8n workflows at zero unplanned downtime for 12 months and cut production incidents by 60% through standardized error handling, validation, and monitoring.

Built MCP servers, a Slack-based AI agent, and the database and tooling layer behind the team's reporting. Experienced with OpenAI, Anthropic, and OpenRouter APIs, REST/OAuth 2.0 integrations, Python, JavaScript, and SQL. Available for remote roles.

---

## Skills

**Automation** — self-hosted n8n · error handling · monitoring · Slack alerting
**APIs** — REST · webhooks · OAuth 2.0 · pagination · retry logic
**LLMs** — OpenAI · Anthropic · classification pipelines · tool calling · MCP servers
**Agents** — Open WebUI · Hermes Agent · OpenRouter · multi-agent orchestration
**Code** — Python · JavaScript (Node.js) · SQL (PostgreSQL, MySQL, SQLite)
**Infra** — AWS · DigitalOcean · Docker · Linux · Git · secrets management

---

## Experience

**AI Engineer** · Smart Marketer · Remote · 2024 – Present
- Ran 10+ production n8n workflows on AWS — zero unplanned downtime over 12 months
- Cut production incidents 60% with standardized exception handling and Git-versioned workflow templates
- Built and deployed custom MCP servers: a client-data database (14 tools) and an audit runner used from Claude and Cursor
- Built an LLM classification pipeline (OpenAI + Anthropic) scoring brand mentions into recurring reports
- Integrated 8+ third-party APIs with OAuth 2.0 refresh, rate limiting, and retries
- Deployed a multi-user chat platform on a Linux VPS with OpenRouter multi-model routing
- Separated dev / staging / prod with environment-variable secrets

**Python Programmer** · Stream Consultant · Lahore, Pakistan · Dec 2023 – Feb 2024
- Automated manual data entry, cutting processing from hours to minutes
- Built scrapers for product, pricing, and listing data from eBay, Amazon, and ticketing sites

---

## MCP Servers

**[smartmarketer-datahub](https://github.com/MehmoodBhutta)** · Python, Postgres, DigitalOcean
Custom AEO database MCP serving client data to Claude and agents: AI-visibility scores (ChatGPT, Google AI Mode, Perplexity), competitors, Shopify report sections, brand-voice/ICP docs with embedding search, and a knowledge graph linking clients. 14 tools — `get_client_profile` returns a client's full picture in one call. Behind a Cloudflare tunnel for team connectors; also powers database questions for the c3po Slack agent. Built for real-numbers-only reporting: agents look up, upload, and build reports from actual data.

**Auditool MCP** · Python, DigitalOcean
Wraps the private aeo-co/auditool repo so teammates run website audits from Claude, Claude Code, or Cursor. Three tools: `start_audit` (background runs, no crawl timeouts), `get_audit_result`, `list_audits`. Shipped as a plug-and-play kit with GitHub sign-in, per-person tokens, and HTTPS.

**Agency Core for c3po** · Filesystem MCP
Read-only filesystem server on the Agency Core folder (GitHub sync every 15 min), letting c3po answer agency questions with source-file citations. Set up from the standard package, not custom-built.

**n8n audit tool** · planned
n8n MCP Server Trigger exposing one `run_aeo_audit` tool so c3po can audit any website from Slack.

---

## Projects

**[Self-Hosted n8n Production Infrastructure](https://github.com/MehmoodBhutta/aeo-visibility-suite)** · AWS, n8n, Slack
Uptime monitoring, Slack alerts, Git-versioned workflows, shared templates. 12 months, zero downtime.

**[AI Search Visibility Benchmarking Tool](https://github.com/MehmoodBhutta/aeo-brand-visibility-tracker)** · Python, LLM APIs
Benchmarks domain citation rates across ChatGPT, Perplexity, Claude, and Gemini. Automated HTML reports.

**[Internal Agent Platform](https://github.com/MehmoodBhutta/brand-intelligence-agent)** · Open WebUI, OpenRouter, n8n
Self-hosted multi-user chat on DigitalOcean with an OAuth Reddit research tool and webhook-triggered automations.

---

<div align="center">

<img src="https://github-readme-stats-woad.vercel.app/api?username=MehmoodBhutta&show_icons=true&bg_color=0a0b0d&border_color=1f2937&title_color=22c55e&icon_color=22c55e&text_color=9ca3af&count_private=true" height="165"/>
<img src="https://github-readme-stats-woad.vercel.app/api/top-langs/?username=MehmoodBhutta&layout=compact&bg_color=0a0b0d&border_color=1f2937&title_color=22c55e&text_color=9ca3af" height="165"/>

<img src="https://streak-stats.demolab.com?user=MehmoodBhutta&theme=dark&background=0A0B0D&border=1F2937&ring=22C55E&fire=22C55E&currStreakLabel=22C55E&sideLabels=9CA3AF&dates=9CA3AF" width="500"/>

<img src="https://github.com/MehmoodBhutta/MehmoodBhutta/blob/output/github-contribution-grid-snake.svg" width="600"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0b0d,50:0f172a,100:0a0b0d&height=120&section=footer&animation=fadeIn"/>
