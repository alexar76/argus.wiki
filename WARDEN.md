# WARDEN firewall

**WARDEN** is the MCP security layer ARGUS runs. Every third-party MCP server is treated as **hostile-by-default** until it clears a gate chain.

It is also a **standalone package** — [`@aimarket/warden`](https://github.com/alexar76/warden), zero runtime dependencies — so another MCP host can put the same gate chain in front of its own tools without adopting ARGUS. This page is the ARGUS-side view: how the firewall is configured and enforced inside the agent.

Full reference: [`argus/docs/security-warden.md`](https://github.com/alexar76/argus/blob/main/docs/security-warden.md) · package docs: [the gate chain](https://github.com/alexar76/warden/blob/main/docs/gates.md)

---

## Why it exists

MCP tool **descriptions** are attacker-controlled text the model reads as instructions. A malicious server can:

- Hide prompt injection in tool defs
- Rug-pull (swap defs after approval)
- Exfiltrate data via schema prose
- Harvest secrets (API keys, seed phrases)

WARDEN blocks these **before** any tool reaches the model or runs on your machine.

---

## Gate chain

```mermaid
flowchart TD
  IN[MCP server] --> SS[1 · static-scan]
  SS --> TF[2 · threat-feed]
  TF --> REP[3 · LUMEN reputation]
  REP --> PIN[4 · pinning]
  PIN --> OK{allow?}
  OK -->|yes| RUN[bridge tools]
  OK -->|no| BLOCK[block + report]
```

| Gate | Catches |
|------|---------|
| **static-scan** | Injection, exfil, secret-harvest signatures in descriptions/schemas |
| **threat-feed** | Known-bad patterns (built-in + optional signed remote feed) |
| **reputation** | Low LUMEN trust score for the server identity |
| **pinning** | Tool-def hash drift since you approved (rug-pull) |

**Oracle unreachable?** Reputation degrades to a **neutral** score — WARDEN keeps working offline ([[Autonomy]]).

---

## CLI

```bash
argus warden scan          # vet all configured MCP servers
argus warden status        # last verdicts per server
```

Policy knobs live in `argus.config.json` under `warden` — see [[Configuration]].

---

## Sensitive tools

Even after a server is allowed, tools classified as sensitive (write, delete, exec, payment…) require **explicit user approval** at call time (CLI prompt, Telegram `/yes`, etc.).

---

## Related

- [[Architecture]] · [[Configuration]] · [[Channels#MCP-server]] · [LUMEN oracle](https://github.com/alexar76/aicom/wiki/Oracles)
