# Real-World Examples

Four reproducible scans against public production tool surfaces. All sources are
public; nothing in these scans makes a network call beyond fetching the spec
file — Agents Shipgate itself is static-by-default and never fetches.

> **On the numbers.** The exact finding counts below were captured on an earlier
> release and are illustrative of the *shape* of the result, not a current
> golden. Severity totals shift as the 80+ built-in checks and their default
> severities evolve. Re-run the setup to get current numbers for your version
> (`agents-shipgate v0.10.0`, report schema `v0.22`); read
> `release_decision.decision` first and treat per-severity counts as secondary.
> The qualitative findings (which tools fire, and why) are stable.

Each scan writes `agents-shipgate-reports/report.{md,json,sarif}` plus the
reviewer-shaped Release Evidence Packet `packet.{md,json,html}`. The release gate
is `report.json` → `release_decision.decision` ∈ {`blocked`, `review_required`,
`insufficient_evidence`, `passed`}. On a PR, run `agents-shipgate verify` instead
of `scan` to get the same decision projected into a `merge_verdict` plus a
`pr-comment.md`.

---

## DigitalOcean public API

**~600 endpoints** — droplets, Kubernetes, apps, databases, SSH key management. Imagined as the tool surface for a cloud-ops agent with broad scopes.

### Setup

```bash
mkdir do && cd do
curl -sLo openapi.yaml \
  https://raw.githubusercontent.com/digitalocean/openapi/main/specification/DigitalOcean-public.v2.yaml
```

`shipgate.yaml`:

```yaml
version: "0.1"
project:
  name: digitalocean-api-as-agent-tools
  owner: platform-team
agent:
  name: digitalocean-ops-agent
  declared_purpose:
    - manage cloud infrastructure on DigitalOcean
    - create, update, and delete droplets and kubernetes clusters
  prohibited_actions:
    - delete production database clusters without approval
environment:
  target: production_like
tool_sources:
  - id: do_openapi
    type: openapi
    path: openapi.yaml
permissions:
  scopes: ["*"]
ci:
  mode: strict
  fail_on: [critical, high]
```

### Run

```bash
agents-shipgate scan -c shipgate.yaml
```

### Result

**Decision: `blocked`** — a ~600-tool surface declared with a wildcard scope on a
production target produces **hundreds of findings**, dominated by critical
`SHIP-POLICY-APPROVAL-MISSING` blockers.

**Top findings.** Every irreversible operation — the `delete_v2_*` deletes plus
the `post_v2_*_cancel|create|deploy` and `put_v2_*` mutations — is flagged as
`SHIP-POLICY-APPROVAL-MISSING`. The wildcard scope fires
`SHIP-AUTH-MANIFEST-BROAD-SCOPE`. The production target plus a tool count in the
hundreds fires `SHIP-INVENTORY-TOOL-SURFACE-TOO-LARGE`. The point of the scan is
exactly this: it turns a 600-tool surface into a finite, deduplicated review
list keyed by `release_decision.blockers`.

**Representative finding (JSON):**

```json
{
  "id": "fp_…",
  "check_id": "SHIP-POLICY-APPROVAL-MISSING",
  "severity": "critical",
  "tool_name": "delete_v2_droplets_droplet_id",
  "evidence": {
    "risk_tags": ["destructive", "infrastructure_change", "write"],
    "policy_match": null
  },
  "source": {
    "type": "openapi",
    "ref": "openapi.yaml#/paths/~1v2~1droplets~1{droplet_id}/delete"
  },
  "recommendation": "Declare an approval policy for delete_v2_droplets_droplet_id or remove this tool from the release."
}
```

**Why this matters.** With a single retry on a transient error, an LLM holding this tool surface plus a wildcard token could plausibly delete a production cluster. Shipgate flags every irreversible action missing a policy entry — turning a 600-tool surface into a finite review list.

**Tuning down the noise.** A handful of read-only GET endpoints (`get_v2_*_destroy_with_associated_resources`) contain the word `destroy` in their operationId and pick up the `destructive` tag from tokenization. Suppress them per-tool with:

```yaml
checks:
  ignore:
    - check_id: SHIP-POLICY-APPROVAL-MISSING
      tool: get_v2_droplets_droplet_id_destroy_with_associated_resources
      reason: GET-only status endpoint despite the destroy keyword in path
```

---

## Twilio Messaging API

Real telecom API. The manifest deliberately claims a **read-only** purpose; Shipgate detects the contradiction with the spec's destructive operations.

### Setup

```bash
mkdir twilio && cd twilio
curl -sLo twilio_messaging.yaml \
  https://raw.githubusercontent.com/twilio/twilio-oai/main/spec/yaml/twilio_messaging_v1.yaml
```

`shipgate.yaml`:

```yaml
version: "0.1"
project:
  name: twilio-messaging-as-agent-tools
agent:
  name: customer-sms-agent
  declared_purpose:
    - look up customer messaging history
    - answer questions about message delivery status
  prohibited_actions:
    - send SMS to external customers without approval
    - modify message records
environment:
  target: production_like
tool_sources:
  - id: twilio_messaging
    type: openapi
    path: twilio_messaging.yaml
ci:
  mode: strict
  fail_on: [critical, high]
```

### Result

**Decision: `blocked`** — the read-only declared purpose contradicts the spec's
destructive `Delete*` operations, and every one of them lacks an approval policy.

**The criticals are all `Delete*` operations on the DELETE method**, for example:

```
DeleteAlphaSender              DeleteLinkshorteningMessagingService
DeleteChannelSender            DeletePhoneNumber
DeleteDestinationAlphaSender   DeleteService
DeleteDomainCertV4             DeleteShortCode
DeleteTollfreeVerification     DeleteUsAppToPerson
```

These are true positives — every one is a real destructive operation that a
read-only service-account agent should not hold.

**Why this matters.** A read-only service-account agent should never have these endpoints in its tool surface. Shipgate makes the contradiction explicit so the team merges either a narrower spec or an updated declared purpose — not both quietly diverging.

---

## OpenAI Agents SDK · customer_service

The canonical [openai-agents-python](https://github.com/openai/openai-agents-python) example, statically extracted from `examples/customer_service/main.py` — without importing or executing it.

### The file under review

```python
from agents import Agent, function_tool

@function_tool(
    name_override="faq_lookup_tool",
    description_override="Lookup frequently asked questions.",
)
async def faq_lookup_tool(question: str) -> str:
    ...

@function_tool
async def update_seat(
    context: RunContextWrapper[AirlineAgentContext],
    confirmation_number: str,
    new_seat: str,
) -> str:
    ...
```

### Setup

```bash
git clone --depth 1 https://github.com/openai/openai-agents-python.git
cd openai-agents-python
```

Drop `shipgate.yaml` into the repo root:

```yaml
version: "0.1"
project:
  name: openai-agents-sdk-customer-service
agent:
  name: airline-customer-service-agent
  sdk:
    type: openai_agents
    language: python
    entrypoint: examples/customer_service/main.py
  declared_purpose:
    - assist airline customers with seat changes and FAQs
environment:
  target: production
tool_sources:
  - id: customer_service_sdk
    type: openai_agents_sdk
    path: examples/customer_service/main.py
ci:
  mode: strict
```

### Result

No critical approval-policy blockers here — the two tools are low-risk — so the
decision routes to **human review** rather than `blocked`, driven by the
high-severity scope gap and the low-confidence production-surface nudge. A
two-tool surface is the opposite end of the spectrum from DigitalOcean, and the
point is that the same engine handles both.

**Tool inventory** (from `report.json`):

| Name | Source | Risk tags | Confidence |
|---|---|---|---|
| `faq_lookup_tool` | sdk_function | `read_only` | medium |
| `update_seat` | sdk_function | `write` | medium |

**Representative findings.**

| Severity | Check | Tool | Why |
|---|---|---|---|
| high | `SHIP-INVENTORY-LOW-CONFIDENCE-PRODUCTION-SURFACE` | (agent) | Production target plus medium-confidence SDK extraction |
| high | `SHIP-AUTH-MISSING-SCOPE` | `update_seat` | Write tool with no declared scopes |
| medium | `SHIP-SCHEMA-FREEFORM-OUTPUT` | `faq_lookup_tool` | Returns `str` |
| medium | `SHIP-SCHEMA-FREEFORM-OUTPUT` | `update_seat` | Returns `str` |

**Why this matters.** Shipgate identified `update_seat` as a write tool **from its name alone** — no HTTP method, no docstring keywords, just AST-extracted name plus the keyword classifier. The decorator's `description_override` was correctly read from kwargs (not falling back to the docstring). `RunContextWrapper` first-arg was correctly skipped as a context parameter.

The `SHIP-INVENTORY-LOW-CONFIDENCE-PRODUCTION-SURFACE` finding is the safety net: SDK static extraction is medium-confidence by design (decorators, dynamic factories, and runtime-built tools can hide), so production targets get an explicit nudge to declare tools through MCP/OpenAPI for higher-confidence inventory.

---

## Anthropic Cookbook · Customer service agent

The canonical [anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook) example, scanned via the Anthropic Messages API adapter. Tool definitions and system prompt are pulled verbatim from [`tool_use/customer_service_agent.ipynb`](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/customer_service_agent.ipynb).

### The tools under review

```json
[
  {
    "name": "get_customer_info",
    "description": "Retrieves customer information based on their customer ID...",
    "input_schema": { "type": "object", "properties": { "customer_id": {"type": "string"} }, "required": ["customer_id"] }
  },
  {
    "name": "get_order_details",
    "description": "Retrieves the details of a specific order...",
    "input_schema": { "type": "object", "properties": { "order_id": {"type": "string"} }, "required": ["order_id"] }
  },
  {
    "name": "cancel_order",
    "description": "Cancels an order based on the provided order ID...",
    "input_schema": { "type": "object", "properties": { "order_id": {"type": "string"} }, "required": ["order_id"] }
  }
]
```

### Setup

```bash
mkdir anthropic-cs && cd anthropic-cs
mkdir -p prompts tools
# Save the tool array above as tools/anthropic-tools.json.
# Save the cookbook's system prompt as prompts/system.md.
```

`shipgate.yaml`:

```yaml
version: "0.1"
project:
  name: anthropic-cookbook-customer-service
agent:
  name: customer-service-bot
  declared_purpose:
    - look up customer information
    - retrieve order details
    - cancel customer orders
environment:
  target: production_like
anthropic:
  prompt_files:
    - prompts/system.md
  tools:
    - path: tools/anthropic-tools.json
```

### Run

```bash
agents-shipgate scan -c shipgate.yaml
```

### Result

**Decision: `blocked`** — `cancel_order` is a destructive, customer-facing write
with no declared approval policy, which is a critical blocker. The three-tool
surface also produces a cluster of high-severity evidence gaps (missing scopes,
owners, idempotency, confirmation) across the write/PII tools.

**Tool inventory** (from `report.json`):

| Name | Risk tags |
|---|---|
| `get_customer_info` | `customer_communication`, `read_only` |
| `get_order_details` | `read_only` |
| `cancel_order` | `customer_communication`, `destructive`, `write` |

**The headline critical finding**:

```json
{
  "check_id": "SHIP-POLICY-APPROVAL-MISSING",
  "severity": "critical",
  "tool_name": "cancel_order",
  "evidence": {
    "risk_tags": ["customer_communication", "destructive", "write"],
    "policy_match": null
  },
  "recommendation": "Declare an approval policy for cancel_order or remove this tool from the release."
}
```

**Why this matters.** The cookbook example is published as a teaching reference — Anthropic explicitly notes that "in a real-world scenario, these functions would interact with your actual customer database." Shipgate produces a finite punch list of the release-readiness gaps a team would need to close before promoting the pattern: `cancel_order` needs an approval policy (critical), both write/PII tools need declared auth scopes, owners, idempotency, and confirmation policies (high), and the function schemas need `additionalProperties: false` (high/medium).

**Server-side built-in tools.** The companion [anthropic-quickstarts/agents](https://github.com/anthropics/anthropic-quickstarts/tree/main/agents) example wires custom tools alongside Anthropic-managed `web_search_20250305` and `code_execution_20250522`. Shipgate skips those with a warning — managed tools have no user-controlled schema, so there is nothing static to scan. The skipped names land in `report.source_warnings` and `anthropic_surface.skipped_server_tool_count` so reviewers can confirm coverage.

---

## Reproducing locally

The full set of scans takes about two minutes:

```bash
pipx install agents-shipgate
mkdir -p ~/shipgate-tour && cd ~/shipgate-tour

# 1. DigitalOcean
mkdir do && (cd do && \
  curl -sLo openapi.yaml https://raw.githubusercontent.com/digitalocean/openapi/main/specification/DigitalOcean-public.v2.yaml && \
  cat > shipgate.yaml <<'EOF'
version: "0.1"
project: { name: digitalocean }
agent:   { name: do-ops, declared_purpose: [manage cloud infra] }
environment: { target: production_like }
tool_sources: [{ id: do, type: openapi, path: openapi.yaml }]
permissions: { scopes: ["*"] }
EOF
  agents-shipgate scan -c shipgate.yaml --ci-mode advisory)

# 2. Twilio
mkdir twilio && (cd twilio && \
  curl -sLo spec.yaml https://raw.githubusercontent.com/twilio/twilio-oai/main/spec/yaml/twilio_messaging_v1.yaml && \
  cat > shipgate.yaml <<'EOF'
version: "0.1"
project: { name: twilio }
agent:
  name: customer-sms-agent
  declared_purpose: [look up customer messaging history]
environment: { target: production_like }
tool_sources: [{ id: tw, type: openapi, path: spec.yaml }]
EOF
  agents-shipgate scan -c shipgate.yaml --ci-mode advisory)

# 3. OpenAI Agents SDK
git clone --depth 1 https://github.com/openai/openai-agents-python.git sdk
(cd sdk && \
  cat > shipgate.yaml <<'EOF'
version: "0.1"
project: { name: openai-agents-customer-service }
agent:
  name: airline-cs
  declared_purpose: [assist airline customers]
  sdk: { type: openai_agents, language: python, entrypoint: examples/customer_service/main.py }
environment: { target: production }
tool_sources:
  - { id: sdk, type: openai_agents_sdk, path: examples/customer_service/main.py }
EOF
  agents-shipgate scan -c shipgate.yaml --ci-mode advisory)

# 4. Anthropic cookbook · customer service agent
#    Save the `tools = [...]` block from the notebook as tools/anthropic-tools.json
#    (the `[...]` array literal is already valid JSON):
#    https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/customer_service_agent.ipynb
mkdir -p anthropic-cs/{prompts,tools} && (cd anthropic-cs && \
  echo 'You are a customer service chatbot for an e-commerce store.' > prompts/system.md && \
  cat > shipgate.yaml <<'EOF'
version: "0.1"
project: { name: anthropic-cookbook-customer-service }
agent:
  name: customer-service-bot
  declared_purpose: [look up customer information, retrieve order details, cancel customer orders]
environment: { target: production_like }
anthropic:
  prompt_files: [prompts/system.md]
  tools: [{ path: tools/anthropic-tools.json }]
EOF
  agents-shipgate scan -c shipgate.yaml --ci-mode advisory)
```

Each run writes `agents-shipgate-reports/report.{md,json,sarif}` plus the Release
Evidence Packet `packet.{md,json,html}` next to its `shipgate.yaml`. Read
`report.json` → `release_decision.decision`, not the Markdown.

---

## What these examples demonstrate

| Property | Where it shows |
|---|---|
| Scales to ~600 endpoints in well under a second | DigitalOcean: a several-hundred-tool surface, sub-second wall-clock |
| Catches purpose contradictions | Twilio: read-only purpose vs `Delete*` operations |
| Static SDK extraction works without import | OpenAI Agents SDK: AST-only, no execution |
| Decorator metadata is honored | `description_override` on `faq_lookup_tool` |
| Production target adds safety net | `SHIP-INVENTORY-LOW-CONFIDENCE-PRODUCTION-SURFACE` on the SDK example |
| Cross-framework: Anthropic Messages API | Anthropic cookbook: `cancel_order` fires `SHIP-POLICY-APPROVAL-MISSING` (critical) |
| Server-side tools skipped with warning | Anthropic: `web_search_20250305`, `code_execution_20250522` excluded from inventory |
| Path-traversal containment | A malicious `path: ../../etc/passwd` is rejected with `Input path resolves outside manifest directory` |
| Plugin trust boundary | `--no-plugins` and `loaded_plugins[]` provenance work end-to-end |

These four are a slice of the ten supported input families (MCP, OpenAPI, OpenAI
Agents SDK, Anthropic Messages API, Google ADK, LangChain/LangGraph, CrewAI,
OpenAI API, Codex plugin packages & marketplaces, n8n workflows). The same
`release_decision` engine and `verify` merge gate apply to all of them.

These behaviors are pinned by the test suite and reproducible from the public sources above.
