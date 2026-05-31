# Agents Shipgate

> The deterministic merge gate for AI-generated agent capability changes.

When a coding agent (Claude Code, Codex, Cursor) or a human changes what an AI agent can do, Agents Shipgate turns that diff into a deterministic merge verdict — **before** the agent gets production-like permissions. This open-source CLI and GitHub Action statically reviews the tools an agent can call: it reads a `shipgate.yaml` manifest, normalizes tools from MCP, OpenAPI, and SDK sources, and produces a deterministic Tool-Use Readiness Report (Markdown, JSON, SARIF).

**Static by default.** No agent execution. No tool calls. No LLM calls. No MCP connections. No network. No telemetry.

```bash
pipx install agents-shipgate
agents-shipgate init --workspace . --write
agents-shipgate scan -c shipgate.yaml
```

---

## Start here

| If you want to… | Read |
|---|---|
| Get a finding in 60 seconds | [Quickstart](Quickstart) |
| Understand the model | [Concepts](Concepts) |
| See it on real public APIs | [Real-World Examples](Real-World-Examples) |
| Write a `shipgate.yaml` | [Manifest Reference](Manifest-Reference) |
| Browse the 28-check catalog | [Check Catalog](Check-Catalog) |
| Wire it into your CI | [CI Recipes](CI-Recipes) |
| Track findings over time | [Baseline Workflow](Baseline-Workflow) |
| Understand the trust posture | [Trust Model](Trust-Model) |
| Write a custom check | [Plugin Authoring](Plugin-Authoring) |
| Debug an error | [Troubleshooting](Troubleshooting) |
| Compare against eval/observability | [FAQ](FAQ) |
| Read the internals | [Architecture](Architecture) |

---

## What it catches

A v0.4.x scan against [DigitalOcean's public OpenAPI](Real-World-Examples#digitalocean-public-api) (~600 endpoints) produces **142 critical, 659 high, 609 medium** findings — most flagging missing approval policies on destructive operations. Against the [Twilio Messaging API](Real-World-Examples#twilio-messaging-api) configured with a *read-only* declared purpose, it correctly flags all 10 `Delete*` operations as scope contradictions. Against the canonical [OpenAI Agents SDK customer_service example](Real-World-Examples#openai-agents-sdk), it picks up `update_seat` as a write tool from name alone — without importing the file. Against the [Anthropic cookbook customer service agent](Real-World-Examples#anthropic-cookbook--customer-service-agent), it flags `cancel_order` as a critical missing-approval finding before the pattern reaches production.

## What it is not

| | |
|---|---|
| **Not** evals | Evals test behavior. Shipgate reviews release artifacts. |
| **Not** observability | Observability records runtime. Shipgate runs before promotion. |
| **Not** a gateway | Gateways enforce access. Shipgate produces review evidence. |

See [FAQ](FAQ) for the longer comparison.

---

## Project links

- **Source:** [github.com/ThreeMoonsLab/agents-shipgate](https://github.com/ThreeMoonsLab/agents-shipgate)
- **Marketplace:** [GitHub Action](https://github.com/marketplace/actions/agents-shipgate)
- **PyPI:** `agents-shipgate`
- **License:** Apache-2.0
- **Security:** see [SECURITY.md](https://github.com/ThreeMoonsLab/agents-shipgate/blob/main/SECURITY.md)
