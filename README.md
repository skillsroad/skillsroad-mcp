<p align="center">
  <a href="https://skillsroad.app">
    <img src="https://skillsroad.app/icon-512.png" alt="Skills Road" width="84" height="84" />
  </a>
</p>

<h1 align="center">Skills Road MCP</h1>

<p align="center">
  <strong>Portable AI skills library and private Evolution Vault over remote MCP.</strong><br/>
  Use the same skills, workflows, and persistent memory across Claude, ChatGPT, Cursor, Codex, Antigravity, Meta Muse, and any MCP client.
</p>

<p align="center">
  <a href="https://skillsroad.app">Website</a> ·
  <a href="https://skillsroad.app/@skillsroad">Official Catalog</a> ·
  <a href="https://skillsroad.app/blog">Blog</a> ·
  <a href="https://skillsroad.app/status">Service Status</a> ·
  <a href="https://www.npmjs.com/package/skillsroad">npm CLI</a>
</p>

---

## Remote MCP Endpoint

Connect directly over **Streamable HTTP** with **OAuth 2.1 (PKCE + Dynamic Client Registration)**. No local server, no Docker container, and no manual API key copy-paste required:

```text
https://skillsroad.app/mcp
```

> **Free plan with no expiration and no credit card required.** Bring your own AI subscriptions and cloud storage.

---

## Quick Setup by Client

### Claude (Web & Desktop)
1. Open **Settings -> Connectors** (or **Integrations**).
2. Click **Add custom connector** and paste:
   ```text
   https://skillsroad.app/mcp
   ```
3. Sign in or create a free Skills Road account and approve the permissions you want to grant.

### Claude Code
```bash
claude mcp add --transport http skillsroad https://skillsroad.app/mcp
```

### Cursor / VS Code / Generic MCP JSON
Add Skills Road to your MCP configuration (`mcp.json`):
```json
{
  "mcpServers": {
    "skillsroad": {
      "url": "https://skillsroad.app/mcp"
    }
  }
}
```

### ChatGPT / Antigravity / Codex / Meta Muse
Add a remote MCP connector pointing to `https://skillsroad.app/mcp` and complete the OAuth 2.1 sign-in flow in your browser. Multiple devices and accounts are supported simultaneously.

### Optional Zero-Dependency CLI
Prefer local skill folders synced with your library? Use the official Node 20+ CLI (`0` runtime dependencies):
```bash
npx skillsroad list --channel skillsroad
npx skillsroad install @skillsroad/bienvenida-a-skills-road --agent all
```
See [skillsroad on npm](https://www.npmjs.com/package/skillsroad) for full CLI documentation.

---

## What You Can Do With Skills Road MCP

- **Portable Skills Across Every AI:** Store your `SKILL.md` instructions, templates, and lightweight scripts once and use them across all your AI apps without repeating context.
- **Private Evolution Vault (Persistent Memory):** Save structured atomic notes and lessons learned per skill (with wikilink graph retrieval) so every connected assistant remembers your preferences and project rules across sessions.
- **Public & Official Skills Catalog:** Discover and install curated free skills from [@skillsroad](https://skillsroad.app/@skillsroad) right inside your chat (including *Welcome to Skills Road*, *Preview Art Director*, *Storage Bridge*, and more).
- **Version History & Safe Proposals:** Compare revisions with server-side SHA-256 checks (`compare_skill`) and review agent-proposed edits (`propose_skill`) before they go live.
- **Bring Your Own AI & Storage (BYO):** Keep heavy media in your own cloud (Google Drive, Dropbox, S3/R2) while Skills Road keeps your skills and indexes fast, lightweight, and portable.

---

## Available MCP Tools (Summary)

| Category | Tools | Purpose |
| :--- | :--- | :--- |
| **Library & Reading** | `list_skills`, `read_own_skill`, `list_skill_package_files`, `read_skill_package_file` | Browse your private skills and read instructions, references, and scripts. |
| **Public Catalog** | `explore_channel_skills`, `install_channel_skill` | Discover and install published skills from public channels such as `@skillsroad`. |
| **Evolution Vault** | `read_skill_memory`, `save_skill_memory`, `query_skill_context` | Read, search, and save structured atomic memory notes without altering base skills. |
| **Authoring & Diff** | `compare_skill`, `propose_skill`, `create_skill`, `update_skill` | Check drift, submit reviewable proposals, or publish skill updates according to connection scopes. |
| **Organization & Media** | `list_groups`, `list_categories`, `list_skill_media`, `create_media_upload_ticket`, `create_media_download_ticket`, `create_package_upload_ticket` | Organize folders and upload/download showcase visuals via single-use 60-second tickets. |

---

## Security & Privacy

- **OAuth 2.1 + PKCE:** Standard authorization flow with fine-grained scopes per connection (`read`, `propose`, `write`, `memory`).
- **Ephemeral Single-Use Tickets:** Binary package and showcase media transfers use short-lived (60 s), single-use upload/download tickets so credentials are never exposed in prompts or shell logs.
- **Private by Default:** Your personal skills and Evolution Vault stay private unless you explicitly publish a skill to a public channel.
- **Live Status & Updates:** Check real-time uptime at [skillsroad.app/status](https://skillsroad.app/status) and monthly changelogs at [skillsroad.app/actualizaciones](https://skillsroad.app/actualizaciones).

---

## About This Repository

This repository hosts the public MCP server manifest (`server.json`) and connection documentation for **Skills Road** (`https://skillsroad.app/mcp`), compatible with the [Official MCP Registry](https://registry.modelcontextprotocol.io) and community MCP directories.

- **Website:** https://skillsroad.app
- **Official Channel:** https://skillsroad.app/@skillsroad
- **Support:** support@skillsroad.app
- **License:** [MIT](./LICENSE) *(Applies strictly to this documentation and manifest repository. The hosted Skills Road platform, backend services, and proprietary catalog features remain closed-source and all rights reserved.)*

---

*En español: Conecta `https://skillsroad.app/mcp` en Claude, ChatGPT, Cursor, Codex, Antigravity o Meta Muse para llevar tus skills y tu Baúl de Memoria privado a cualquier IA, con plan gratis sin caducidad ni tarjeta.*
