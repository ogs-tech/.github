# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the **OGS tech** GitHub organization's special `.github` repository. It controls the org's public presence on GitHub.

- `profile/README.md` — renders as the organization's public profile on the OGS tech GitHub org page
- `README.md` — repository-level description

## Key Files

| File | Purpose |
|---|---|
| `profile/README.md` | Public org profile — visible to everyone on GitHub |
| `README.md` | Repo description and roadmap |
| `docs/` | Org-wide documentation hub — Partner projects and tools (see below) |

## Documentation Hub (`docs/`)

`docs/` is the organization-wide documentation, organized by **Partner** projects and **Tools**:

- **`docs/explanation/`** — the umbrella itself: [`brand-architecture.md`](docs/explanation/brand-architecture.md), `glossary.md`
- **`docs/brand/`** — brand identity from the Guia de Marca, Ed. 03: `company.md` (mission/vision/values), `visual-identity.md` (logo, color, type)
- **`docs/partner/`** — Partner, "build together" (Alephee, Noordhen, Pilates Para Todos)
- **Tools** (no page of their own) — Catalog (`useogs.com/catalog`), Console (`console.useogs.com`) and AIR IDE (`ogs-tech/air-ide`, open source)

Each partner project is a **single `README.md`** that frames it in the umbrella and links out to
its repo. The hub deliberately does **not** carry per-project Diátaxis quadrants — that detail lives
in each project's repo and would only be duplicated here.
Conventions:

- **Language: English.** (`README.pt-BR.md` translates the main hub pages.)
- **Only active projects** appear in the profile and the hub.
- **Link, don't duplicate:** detailed docs live in each repo (e.g. `alephee/docs/`, `noordhen/docs/`).
- **What does live here:** `docs/brand/` (identity) and `docs/explanation/` (the brand model) —
  both genuinely org-wide and not duplicated in any repo.
- When adding a new partner project, add a single framing `README.md` under `docs/partner/`.

## Guidelines

- **Markdown only** — no build steps, no dependencies, no CI pipelines currently
- Changes to `profile/README.md` are **immediately visible** on the public GitHub org page — review carefully before committing
- Keep `profile/README.md` concise and aligned with OGS tech's mission: SaaS, AI/autonomous agents, and open source

## Roadmap (planned additions)

This repo may eventually centralize:
- Reusable GitHub Actions workflows (`.github/workflows/`)
- Issue and pull request templates (`.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`)
- Organization-wide default settings
