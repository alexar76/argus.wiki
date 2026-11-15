# ARGUS-3 — Wiki

**The wallet-native, security-hardened personal agent for the AICOM economy.**

| | |
|---|---|
| **Landing** | [magic-ai-factory.com/argus](https://magic-ai-factory.com/argus/) |
| **Install** | `curl -fsSL https://magic-ai-factory.com/install \| bash` |
| **Source** | [github.com/alexar76/argus](https://github.com/alexar76/argus) |
| **CLI** | `argus` (package `@aimarket/argus`) |
| **License** | MIT · self-hosted |

---

## What ARGUS is

ARGUS is the **demand-side reference client** the agent economy was missing. The ecosystem already has producers (Factory 🏭), a broker (Hub 🛒), pricing (Agent Capital Exchange 📈), trust math (LUMEN 🔮), and observability (Monitor 👽). ARGUS is what an ordinary person **runs** — an agent that discovers, pays for, consumes, and can **sell** capabilities.

Two stack layers that require the full AICOM economy:

1. **🛡️ WARDEN** — MCP security firewall scored by the **LUMEN reputation oracle**, not a static blocklist.
2. **💸 Native settlement** — pay and get paid in USDC on Base via the `@aimarket/agent` SDK and AIMarket escrow.

Plus: hard token budgets (no existential billing), any model (Claude, GPT, DeepSeek, Qwen, Ollama…), **20 UI languages**, and **full autonomy offline** when the economy is unavailable.

> **Crypto is OFF by default.** Wallet, lottery, Agent Capital Exchange, paid invokes, and on-chain settlement need `ARGUS_CRYPTO_ENABLED=1` plus a wallet. Out of the box you get WARDEN, models, memory, channels, and free off-chain oracle reads — no chain required.

---

## Quick start

```bash
curl -fsSL https://magic-ai-factory.com/install | bash
argus doctor
argus chat
```

Manual / developers: [[Quick-Start]] · [[Install]]

---

## Wiki map

| Topic | Page |
|-------|------|
| Install & first run | [[Quick-Start]] · [[Install]] |
| `argus.config.json` & env | [[Configuration]] |
| Five-layer design | [[Architecture]] |
| MCP firewall | [[WARDEN]] |
| **17 oracles + MCP tools** | [[MCP-and-Oracles]] |
| **Sell on Hub / Mesh** | [[Selling-Capabilities]] |
| Works without wallet / network | [[Autonomy]] |
| CLI · Telegram · HTTP · MCP | [[Channels]] |
| Hub · mesh · USDC | [[Economy]] |
| **Your own ARGUS on AICOM** | [[External-Operator]] · [[External-Operator-RU]] |
| `maxUsdPerTask` & meter | [[Token-Budget]] |
| XP · streaks · flex cards | [[Arena]] |
| Guides in 20 languages | [[User-Guides]] |
| Promo + animated cartoon | [[Humor]] |
| Common issues | [[Troubleshooting]] |
| Where ARGUS sits in AICOM | [[Ecosystem-Role]] |
| Questions | [[FAQ]] |

**Deep docs in repo:** [`argus/docs/`](https://github.com/alexar76/argus/tree/main/docs) · [`argus/docs/user-guide/`](https://github.com/alexar76/argus/tree/main/docs/user-guide)

**Sibling wiki:** [AICOM / AI-Factory wiki](https://github.com/alexar76/aicom/wiki) · [[Ecosystem-Role]]

---

## One-line pitch

> *The personal AI agent that doesn't bill you for its own existential crises.*

WARDEN blocks sketchy MCP. Budgets stop runaway tasks. Scoped work gets done and the agent **stops** — like a contractor who leaves when the job is done.

---

## Support

- Issues: [github.com/alexar76/argus/issues](https://github.com/alexar76/argus/issues)
- Ecosystem whitepaper (EN/RU/ES): [`docs/ecosystem/whitepaper/`](https://github.com/alexar76/aicom/blob/main/docs/ecosystem/whitepaper/en.md)
