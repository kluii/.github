<div align="center">

[![Klui — Your server, your data, your applications](./assets/banner.png)](https://klui.fr)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/klui-white.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/klui-dark.svg" />
  <img src="./assets/klui-dark.svg" alt="Klui" width="110" />
</picture>

## Your server, your data, your applications.

A minimalist, self-hosted, open-source, and agent-native productivity ecosystem.

[![Website](https://img.shields.io/badge/Website-klui.fr-%2309090b?style=flat-square&logoColor=white)](https://klui.fr)
[![Self-Hosted](https://img.shields.io/badge/Self--Hosted-Docker%20Compose-%2327272a?style=flat-square&logoColor=white)](https://klui.fr)
[![Auth](https://img.shields.io/badge/Auth-OIDC%20SSO-%2318181b?style=flat-square&logoColor=white)](https://klui.fr)
[![AI-Ready](https://img.shields.io/badge/AI--Ready-MCP%20Native-%2309090b?style=flat-square&logoColor=white)](https://klui.fr)

</div>

---

## The Ecosystem

| Project | Description | Link |
| --- | --- | --- |
| **Klui Board** | Minimalist real-time Kanban board with built-in MCP server | [board.klui.fr](https://board.klui.fr) |
| **Klui Todo** | Hybrid daily todo & weekly agenda with recurrence and built-in MCP server | [todo.klui.fr](https://todo.klui.fr) |
| **Klui App** | Unified OIDC SSO & identity portal for the Klui ecosystem | [klui.fr](https://klui.fr) |
| **Klui Design Kit** | Shared monochrome design system and UI guidelines | [github.com/kluii/Design-kit](https://github.com/kluii/Design-kit) |
| **Klui Landing** | Public showcase built with Next.js & Payload CMS | [klui.fr](https://klui.fr) |

---

## Preview

<div align="center">

[![Klui Landing preview](./assets/landing-preview.png)](https://klui.fr)

*Live showcase at klui.fr*

</div>

---

## Philosophy

- **Self-Hosted First** — Keep full ownership of your data; deploy on your own server with Docker Compose.
- **Single Identity (OIDC SSO)** — One account across all Klui apps via Better Auth and OAuth 2.0 / OIDC.
- **Isolated MCP Servers** — Every app exposes its own `/api/mcp` endpoint with per-user scoped API keys for AI agents.
- **Minimalist & Open-Source** — Monochrome dark/light UI, zero visual clutter, open code.

---

## Architecture & Stack

```mermaid
flowchart LR
    U["Users"] --> SSO["Klui App (OIDC SSO)"]
    SSO --> B["Klui Board"]
    SSO --> T["Klui Todo"]
    AI["AI Agents"] -->|"Scoped key"| BM["Board /api/mcp"] --> B
    AI -->|"Scoped key"| TM["Todo /api/mcp"] --> T
    B --> PG["PostgreSQL"]
    T --> PG
```

TanStack Start · Next.js · React · TypeScript · Tailwind CSS v4 · Drizzle ORM · PostgreSQL · Better Auth · MCP SDK · Docker Compose

---

## Links & Contact

<div align="center">

[klui.fr](https://klui.fr) · [klui@wyliam.fr](mailto:klui@wyliam.fr) · France

</div>
