# Brand Architecture — the OGS umbrella

<!-- nav -->
[Docs](../) › Brand Architecture

> *Understanding-oriented.* This page explains how OGS tech is structured and where every
> project and tool fits.

OGS tech (legal entity **Odenir Gomes Solutions**, CNPJ 54.705.657/0001-83, São Paulo/SP)
works through one umbrella with two fronts, both backed by the same engineering: **Partner**
projects, built together with each client, and the **Tools** that support the work.

```
                  OGS tech
        "Your business. Further. Future-Ready."
                      │
        ┌─────────────┴─────────────┐
     Partner                      Tools
     build together               Catalog · Console · AIR IDE
     (bespoke)
```

---

## Partner — *build together*

Bespoke apps and support. OGS creates, hosts and maintains them, and keeps going after delivery.
Two service types:

| Service | What OGS provides | Partner |
|---|---|---|
| **Engineering** | Software engineering as a service | **Alephee** — marketplace integration platform · **Pilates Para Todos** — studio console |
| **Support** | Ongoing operations support | **Noordhen** — custom operations platform for Noordhen Brasil |

→ Docs: [partner/](../partner/)

---

## Tools

| Tool | What it is | Where |
|---|---|---|
| **Catalog** | See prices, build your order and send the summary on WhatsApp. | [useogs.com/catalog](https://useogs.com/catalog) |
| **Console** | Follow sites and orders, from idea to delivery. | [console.useogs.com](https://console.useogs.com) |
| **AIR IDE** | The IDE built to work with AI from the ground up. Open source. | [`ogs-tech/air-ide`](https://github.com/ogs-tech/air-ide) |

---

## Mapping to repositories

| Path | Repository |
|---|---|
| Partner · Alephee | `ogs-tech/alephee` (+ 6 sub-services) |
| Partner · Noordhen | `ogs-tech/noordhen` |
| Partner · Pilates Para Todos | `ogs-tech/pilates-para-todos-console` |
| Tool · Console | `ogs-tech/ogs-console` |
| Tool · AIR IDE | `ogs-tech/air-ide` |

Inactive, legacy and archived projects are intentionally **not** documented here.

---

See also: [Glossary](glossary.md)

---

↑ [Docs Hub](../)
