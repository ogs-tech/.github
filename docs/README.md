# OGS tech — Documentation Hub

**English** · [Português](README.pt-BR.md)

> **Technology that takes your business further.** · *Your business. Further. Future-Ready.*

This is the organization-wide documentation hub for **OGS tech** (Odenir Gomes Solutions).
It is organized around the **three verticals** — how people work with OGS: use and contribute, hire it ready, or build together.
Detailed product docs live in each repository; this hub frames them and links out.

- **Vertical-first:** docs are grouped by vertical (Community, Enterprise, Partner), not by folder.
- **Link, don't duplicate:** product docs (tutorials, how-to, reference, architecture) live in
  each repo. This hub frames each product and links out — it does **not** copy them.
- **Hub, not silo:** what lives here is genuinely org-wide — the verticals model, the
  cross-vertical explanation, and a one-page frame per product.

---

## The umbrella at a glance

```
OGS tech (Odenir Gomes Solutions)
│
├── Community ... use and contribute · open tools you run yourself
│     ├── Press (open-source door) ... CMS core, scaffolder
│     ├── Agent AI ................... AI core
│     └── Superset AI ................ Claude-tooling desktop apps
│
├── Enterprise .. hire it ready · packaged products with support
│     ├── Press Cloud ... managed multi-tenant Press SaaS
│     ├── Co. ........... done-for-you IT services for Brazilian SMBs (runs the Press)
│     └── Royale IQ ..... influencers niche · pro bono
│
├── Partner ..... build together · bespoke apps and support
│     ├── Alephee ....... marketplace integration platform
│     └── Noordhen ...... custom operations platform
│
└── Tools across all verticals
      ├── Catalog ... prices and order builder (useogs.com/catalog)
      ├── Console ... follow sites and orders (console.useogs.com)
      └── AIR IDE ... the IDE built for AI, open source (ogs-tech/air-ide)
```

See [Brand Architecture](explanation/brand-architecture.md) for the full picture and
[How it connects](explanation/how-it-connects.md) for the flow between verticals.
For the brand *identity* — mission, values, logo, color, typography — see [Brand](brand/).

---

## Navigate by vertical

### ⚙️ [Community](community/) — *use and contribute*
| Product | What it is | Repo |
|---|---|---|
| [Press](community/press/) | CMS core, open-source door (`@nis/create` scaffolder) | [studio-press-cli ↗](https://github.com/ogs-tech/studio-press-cli) |
| [Agent AI](community/agent-ai/) | AI core powering Royale IQ | [royale-agent-ai-app ↗](https://github.com/ogs-tech/royale-agent-ai-app) |
| [Superset AI](community/superset-ai/) | Claude-tooling desktop apps | [superset-ai-app ↗](https://github.com/ogs-tech/superset-ai-app) |

### 🏭 [Enterprise](enterprise/) — *hire it ready*
| Product | What it is | Docs |
|---|---|---|
| [Press](enterprise/press/) | Content-site platform — three doors over one engine | [product](enterprise/press/) |
| [Press Cloud](enterprise/press-cloud/) | Managed multi-tenant Press SaaS (the Cloud door) | [product](enterprise/press-cloud/) |
| [Co.](enterprise/co/) | Done-for-you IT services for SMBs | [product](enterprise/co/) |
| [Royale IQ](enterprise/royale-iq/) | AI coach for Clash Royale players (pro bono) | [product](enterprise/royale-iq/) |

### 🤝 [Partner](partner/) — *build together*
| Product | What it is | Docs |
|---|---|---|
| [Alephee](partner/alephee/) | Marketplace integration platform (engineering partner) | [repo docs ↗](https://github.com/ogs-tech/alephee/tree/main/docs) |
| [Noordhen](partner/noordhen/) | Custom operations platform for Noordhen Brasil (support partner) | [repo docs ↗](https://github.com/ogs-tech/noordhen/tree/main/docs) |

### Tools across all verticals
- **Catalog** — see prices, build your order and send the summary on WhatsApp ([useogs.com/catalog](https://useogs.com/catalog)).
- **Console** — follow sites and orders, from idea to delivery ([console.useogs.com](https://console.useogs.com)).
- **AIR IDE** — the IDE built to work with AI from the ground up. Open source ([ogs-tech/air-ide](https://github.com/ogs-tech/air-ide)).

---

## Planning & boards

Day-to-day planning runs on **Trello**. Two boards track the work (board names are kept as-is):

| Board | Scope |
|---|---|
| [OGS Tech HQ](https://trello.com/b/JpvCIoWc/ogs-tech-hq) | Organization-wide — verticals, GTM, operations |
| [OGS Tech Engine](https://trello.com/b/3lPid3OR/ogs-tech-engine) | The machine room — engineering & product execution |

> Access is restricted to the OGS team. These boards are the source of truth for *work in
> progress*; this hub documents the *stable* picture.

---

## Conventions for contributors

- **Language:** English.
- **One home per codebase:** a repo is documented once under its primary vertical. Community holds
  the *technical / open* framing; Enterprise holds the *product / go-to-market* framing and cross-links.
- **Link, don't duplicate:** detailed docs live in each repo — the product page here links to
  them, it does not copy them.
- **Markdown only:** no build step, no dependencies (see [CLAUDE.md](../CLAUDE.md)).

---

*Odenir Gomes Solutions (OGS) · CNPJ 54.705.657/0001-83 · São Paulo/SP · founded 2024-04-12*
*[useogs.com](https://useogs.com)*
