# Quickstart

Get a meaningful finding on your own tool surface in under two minutes. Requires Python 3.12+.

## 1. Install

```bash
pipx install agents-shipgate     # recommended (isolated)
# or
python -m pip install agents-shipgate
```

Verify:

```bash
agents-shipgate --version
# Agents Shipgate 0.2.0
```

## 2. Generate a starter manifest

Run from the root of your repo:

```bash
agents-shipgate init --workspace . --write
```

`init` walks the workspace, detects MCP / OpenAPI / OpenAI API artifacts (look for `tools/*.json`, `*openapi*.yaml`, `prompts/*.md`, etc.), and writes a `shipgate.yaml` skeleton with `CHANGE_ME` markers for things it can't infer (declared purpose, ownership, policies).

If you have nothing to detect, copy this minimal manifest:

```yaml
version: "0.1"
project:
  name: my-agent
agent:
  name: my-agent
  declared_purpose:
    - explain what this agent is allowed to do
environment:
  target: local
tool_sources:
  - id: tools
    type: mcp
    path: mcp_tools.json
```

## 3. Scan

```bash
agents-shipgate scan -c shipgate.yaml
```

You should see a summary, top findings, and `agents-shipgate-reports/report.md` + `report.json` written to disk.

```
Status: warnings_detected
Critical: 0  High: 3  Medium: 5
Human review: recommended
Top findings:
  - SHIP-AUTH-MISSING-SCOPE: write_record lacks declared auth scopes
  - SHIP-DOC-MISSING-DESCRIPTION: legacy_action has a missing or too-short description
  - ...
Reports:
  - agents-shipgate-reports/report.md
  - agents-shipgate-reports/report.json
```

## 4. Try it on a real public API

Don't have your own tool surface yet? Borrow DigitalOcean's:

```bash
mkdir do-test && cd do-test
curl -sLo openapi.yaml \
  https://raw.githubusercontent.com/digitalocean/openapi/main/specification/DigitalOcean-public.v2.yaml
cat > shipgate.yaml <<'EOF'
version: "0.1"
project:
  name: digitalocean-test
agent:
  name: do-ops-agent
  declared_purpose:
    - manage cloud infrastructure
environment:
  target: production_like
tool_sources:
  - id: do
    type: openapi
    path: openapi.yaml
permissions:
  scopes: ["*"]
EOF
agents-shipgate scan -c shipgate.yaml
```

You'll see ~140 critical findings — every destructive endpoint missing a policy entry. See [Real-World Examples](Real-World-Examples) for the full walkthrough.

## 5. Wire it into CI

Drop this into `.github/workflows/shipgate.yml`:

```yaml
name: Agents Shipgate
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  shipgate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ThreeMoonsLab/agents-shipgate@v0.2.0
        with:
          ci_mode: advisory
          pr_comment: 'true'
```

See [CI Recipes](CI-Recipes) for GitLab CI, CircleCI, and strict-mode patterns.

## Common next steps

- Suppress a known finding → see [Manifest Reference § checks.ignore](Manifest-Reference#checksignore)
- Track findings over time → see [Baseline Workflow](Baseline-Workflow)
- Understand what each check means → see [Check Catalog](Check-Catalog)
- Got an unexpected error → see [Troubleshooting](Troubleshooting)
