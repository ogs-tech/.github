# Brand Architecture — the OGS umbrella

<!-- nav -->
[Docs](../) › Brand Architecture

> *Understanding-oriented.* This page explains how OGS tech is structured into three
> **verticals** plus two cross-cutting **tools**, and where every product and service fits.

OGS tech (legal entity **Odenir Gomes Solutions**, CNPJ 54.705.657/0001-83, São Paulo/SP)
works through three verticals under one umbrella. Each vertical is a different **way of working
with OGS**, all backed by the same engineering. Three tools (Catalog, Console and AIR IDE) serve every vertical.

```
                          OGS tech
                "Your business. Further. Future-Ready."
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                          │
    Community                 Enterprise                  Partner
    use and contribute        hire it ready               build together
    (open, self-run)          (packaged, supported)       (bespoke)

        └──────── Catalog · Console · AIR IDE — tools across all verticals ┘
```

---

## Community — *use and contribute*

Open tools you install and run yourself. Code in plain sight, no contract. For people who code
and want autonomy.

| Component | Type | Note |
|---|---|---|
| **Press** (open-source door) | CMS core · scaffolder | the free, self-hosted door of the Press; becomes Enterprise Press via Cloud and Co. |
| **Agent AI** | AI core | powers the Royale IQ app |
| **Superset AI** | Claude-tooling desktop apps | helps people use Claude and its adaptations |

→ Docs: [community/](../community/)

---

## Enterprise — *hire it ready*

Packaged products that already run, with support. Faster and cheaper than a project from zero.
For companies that want results now.

### Press — three doors, one engine
The Press is sold through three doors depending on the buyer:

| Door | Audience | Model |
|---|---|---|
| **Open Source** | developers | free, self-hosted (lives in Community) |
| **Cloud** | agencies | managed, paid (Press Cloud) |
| **Co.** | SMBs | done-for-you (Co. runs the Press for them) |

### Co. — *done-for-you IT services*
Co. provides managed IT services and **operates the Press** on behalf of clients.

| Segment | Audience | Note |
|---|---|---|
| **Empresas** *(primary)* | Brazilian SMBs | the main revenue segment |
| **Influencers** *(niche)* | creators treated as a company | includes **Royale IQ** |

### Royale IQ — *pro bono, influencers niche*
An AI coach for Clash Royale players. Powered by **Agent AI** (Community). Positioned as pro bono
within the influencers niche.

→ Docs: [enterprise/](../enterprise/)

---

## Partner — *build together*

Bespoke apps and support. OGS creates, hosts and maintains them, and keeps going after delivery.
Deliverables **may use the Press**. Two service types:

| Service | What OGS provides | Partner |
|---|---|---|
| **Engineering** | Software engineering as a service | **Alephee** — building its marketplace integration platform |
| **Support** | Ongoing operations support | **Noordhen** — custom operations platform for Noordhen Brasil |

→ Docs: [partner/](../partner/)

---

## Tools across all verticals

| Tool | What it is | Where |
|---|---|---|
| **Catalog** | See prices, build your order and send the summary on WhatsApp. | [useogs.com/catalog](https://useogs.com/catalog) |
| **Console** | Follow sites and orders, from idea to delivery. | [console.useogs.com](https://console.useogs.com) |
| **AIR IDE** | The IDE built to work with AI from the ground up. Open source. | [`ogs-tech/air-ide`](https://github.com/ogs-tech/air-ide) |

---

## Mapping verticals to repositories

The verticals do not map 1:1 to folders on disk. This is the canonical mapping:

| Vertical path | Repository / folder |
|---|---|
| Partner · Engineering | `alephee/` (+ 6 sub-services) |
| Partner · Support | `noordhen/` |
| Community · Press (OSS) / Enterprise · Press | `internal/studio-press-cli` (Press CLI) |
| Enterprise · Press Cloud | `internal/studio-press-cloud` |
| Enterprise · Royale IQ / Community · Agent AI | `internal/royale-agent-ai-app` |
| Community · Superset AI | `internal/superset-ai-app` (Superset AI App) |
| Tool · AIR IDE | `ogs-tech/air-ide` |

> **Why Community vs Enterprise for the same repo?** A single codebase can appear under both
> verticals. Community documents *how it is built* (technical reference); Enterprise documents
> *how it is packaged and sold* (product framing). The two cross-link rather than duplicate.

Legacy and archived projects (`_legacy/`) are intentionally **not** documented here.

---

See also: [How it connects](how-it-connects.md) · [Glossary](glossary.md)

---

↑ [Docs Hub](../)
