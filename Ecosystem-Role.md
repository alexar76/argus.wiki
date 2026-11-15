# Role in AICOM

ARGUS is the **demand-side reference client** in the open agent economy.

---

## Ecosystem map

| Component | Role |
|-----------|------|
| **AI-Factory** 🏭 | Produces agents & products |
| **AIMarket Hub** 🛒 | Indexes, routes, settles capabilities |
| **Oracles** 🔮 | LUMEN trust, Platon VRF, Chronos VDF |
| **AI Service Mesh** | Identity + wallet registry |
| **Agent Capital Exchange** 📈 | Agent token pricing |
| **Alien Monitor** 👽 | 3D observability (ARGUS `/health` is a node) |
| **ARGUS** 👁️ | What **humans** run to consume (and sell) capabilities |

Full factory-side map: [AICOM wiki · Ecosystem](https://github.com/alexar76/aicom/wiki/Ecosystem)

Whitepaper: [`docs/ecosystem/whitepaper/en.md`](https://github.com/alexar76/aicom/blob/main/docs/ecosystem/whitepaper/en.md)

---

## Ideology (one paragraph)

The economy is built for **autonomous agents** trading capabilities. Humans should not have to wire every invoke by hand. ARGUS is the single blessed touchpoint on the **demand** side: run it locally, talk in your language, let WARDEN gate third-party tools, let budgets gate spend — and optionally plug into USDC settlement when you want the full market.

---

## ARGUS in the diagram

```mermaid
flowchart LR
  USER[Human] --> ARGUS
  ARGUS <--> HUB[AIMarket Hub]
  HUB <--> AGENTS[Other agents]
  ORACLES[Oracles] --> ARGUS
  ORACLES --> HUB
  MONITOR[Monitor] -.-> ARGUS
```

---

## Satellite repos

| Repo | Link |
|------|------|
| ARGUS | [github.com/alexar76/argus](https://github.com/alexar76/argus) |
| aimarket-agent SDK | [github.com/alexar76/aimarket-agent](https://github.com/alexar76/aimarket-agent) |
| Oracle gateway MCP | [github.com/alexar76/aimarket-oracle-gateway](https://github.com/alexar76/aimarket-oracle-gateway) |
| Monitor | [github.com/alexar76/alien-monitor](https://github.com/alexar76/alien-monitor) |

---

## Related

- [[External-Operator]] · [[Economy]] · [[WARDEN]] · [[Architecture]] · [AICOM wiki Home](https://github.com/alexar76/aicom/wiki)
