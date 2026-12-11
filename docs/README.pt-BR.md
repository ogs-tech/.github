# OGS tech — Hub de Documentação

[English](README.md) · **Português**

> **Tecnologia que leva o seu negócio além.** · *Your business. Further. Future-Ready.*

Este é o hub de documentação de toda a organização **OGS tech** (Odenir Gomes Solutions).
Ele é organizado em torno das **três verticais** — como se trabalha com a OGS: use e contribua, contrate pronto ou construa junto.
A documentação detalhada de cada produto vive no seu repositório; este hub enquadra e aponta.

- **Vertical em primeiro lugar:** os docs são agrupados por vertical (Community, Enterprise, Partner), não por pasta.
- **Aponte, não duplique:** os docs de produto (tutoriais, how-to, referência, arquitetura) vivem
  em cada repo. Este hub enquadra cada produto e aponta para eles — **não** os copia.
- **Hub, não silo:** o que vive aqui é genuinamente org-wide — o modelo de verticais, a
  explicação entre verticais e uma página de enquadramento por produto.

---

## O guarda-chuva num relance

```
OGS tech (Odenir Gomes Solutions)
│
├── Community ... use e contribua · ferramentas abertas que você roda por conta própria
│     ├── Press (porta open source) ... core do CMS, scaffolder
│     ├── Agent AI .................... core de IA
│     └── Superset AI ................. apps desktop de tooling do Claude
│
├── Enterprise .. contrate pronto · produtos empacotados, com suporte
│     ├── Press Cloud ... Press SaaS gerenciado e multi-tenant
│     ├── Co. ........... serviços de TI done-for-you para PMEs brasileiras (opera o Press)
│     └── Royale IQ ..... nicho de influencers · pro bono
│
├── Partner ..... construa junto · apps e suporte sob medida
│     ├── Alephee ....... plataforma de integração com marketplaces
│     └── Noordhen ...... plataforma de operações sob medida
│
└── Ferramentas em todas as verticais
      ├── Catálogo ... preços e montagem de pedido (useogs.com/catalog)
      ├── Console ... acompanhe sites e pedidos (console.useogs.com)
      └── AIR IDE ... a IDE feita para IA, código aberto (ogs-tech/air-ide)
```

Veja [Arquitetura de Marca](explanation/brand-architecture.md) para o quadro completo e
[Como se conecta](explanation/how-it-connects.md) para o fluxo entre as verticais.
Para a *identidade* de marca — missão, valores, logo, cor, tipografia — veja [Brand](brand/).

---

## Navegue por vertical

### ⚙️ [Community](community/) — *use e contribua*
| Produto | O que é | Repo |
|---|---|---|
| [Press](community/press/) | Core do CMS, porta open source (scaffolder `@nis/create`) | [studio-press-cli ↗](https://github.com/ogs-tech/studio-press-cli) |
| [Agent AI](community/agent-ai/) | Core de IA que move o Royale IQ | [royale-agent-ai-app ↗](https://github.com/ogs-tech/royale-agent-ai-app) |
| [Superset AI](community/superset-ai/) | Apps desktop de tooling do Claude | [superset-ai-app ↗](https://github.com/ogs-tech/superset-ai-app) |

### 🏭 [Enterprise](enterprise/) — *contrate pronto*
| Produto | O que é | Docs |
|---|---|---|
| [Press](enterprise/press/) | Plataforma de sites de conteúdo — três portas sobre um engine | [produto](enterprise/press/) |
| [Press Cloud](enterprise/press-cloud/) | Press SaaS gerenciado e multi-tenant (a porta Cloud) | [produto](enterprise/press-cloud/) |
| [Co.](enterprise/co/) | Serviços de TI done-for-you para PMEs | [produto](enterprise/co/) |
| [Royale IQ](enterprise/royale-iq/) | Coach com IA para jogadores de Clash Royale (pro bono) | [produto](enterprise/royale-iq/) |

### 🤝 [Partner](partner/) — *construa junto*
| Produto | O que é | Docs |
|---|---|---|
| [Alephee](partner/alephee/) | Plataforma de integração com marketplaces (parceiro de engenharia) | [docs do repo ↗](https://github.com/ogs-tech/alephee/tree/main/docs) |
| [Noordhen](partner/noordhen/) | Plataforma de operações personalizada da Noordhen Brasil (parceiro de suporte) | [docs do repo ↗](https://github.com/ogs-tech/noordhen/tree/main/docs) |

### Ferramentas em todas as verticais
- **Catálogo** — veja preços, monte seu pedido e envie o resumo pelo WhatsApp ([useogs.com/catalog](https://useogs.com/catalog)).
- **Console** — acompanhe sites e pedidos, da ideia à entrega ([console.useogs.com](https://console.useogs.com)).
- **AIR IDE** — a IDE feita para trabalhar com IA desde a base. Código aberto ([ogs-tech/air-ide](https://github.com/ogs-tech/air-ide)).

---

## Planejamento & quadros

O planejamento do dia a dia roda no **Trello**. Dois quadros acompanham o trabalho (os nomes dos quadros foram mantidos):

| Quadro | Escopo |
|---|---|
| [OGS Tech HQ](https://trello.com/b/JpvCIoWc/ogs-tech-hq) | Toda a organização — verticais, GTM, operações |
| [OGS Tech Engine](https://trello.com/b/3lPid3OR/ogs-tech-engine) | A sala de máquinas — engenharia & execução de produto |

> O acesso é restrito ao time OGS. Esses quadros são a fonte da verdade do *trabalho em
> andamento*; este hub documenta o quadro *estável*.

---

## Convenções para quem contribui

- **Idioma:** inglês. (As versões `README.pt-BR.md` traduzem os hubs principais.)
- **Uma casa por codebase:** um repo é documentado uma vez sob sua vertical principal. A Community guarda
  o enquadramento *técnico / aberto*; a Enterprise guarda o de *produto / go-to-market* e faz cross-link.
- **Aponte, não duplique:** os docs detalhados vivem em cada repo — a página de produto aqui
  aponta para eles, não os copia.
- **Só Markdown:** sem build, sem dependências (veja [CLAUDE.md](../CLAUDE.md)).

---

*Odenir Gomes Solutions (OGS) · CNPJ 54.705.657/0001-83 · São Paulo/SP · fundada em 2024-04-12*
*[useogs.com](https://useogs.com)*
