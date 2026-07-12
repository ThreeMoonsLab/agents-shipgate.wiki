# 2026 Open-Source Agent Tool-Surface Study

> **Prepublication research browser.** The current public artifacts contain the
> preregistered catalog, fixed repository snapshots, historical-corpus lineage,
> and workflow status. They do not contain completed scan findings, project
> rankings, or runtime-safety claims.

[Website integration and preview: ThreeMoonsLab/web PR #44 →](https://github.com/ThreeMoonsLab/web/pull/44)

The canonical no-login browser will be available at
[threemoonslab.com/research/agent-tool-surface-study-2026](https://threemoonslab.com/research/agent-tool-surface-study-2026/)
when that website change is published.

---

## Research question

> **Sandbox controls can. Evals measure does. Agents Shipgate reviews should vs. can before merge.**

Sandboxes constrain runtime capability. Evals observe behavior in tested
scenarios. Agents Shipgate compares the static tool authority introduced by a
change with the purpose, scopes, and controls reviewers intended to approve.

**Static only:** Agents Shipgate does not execute the agent, replace runtime
sandboxing, or prove runtime behavior.

The study asks what static tool-surface risk signals and review or coverage gaps
are visible across fixed snapshots of prominent open-source Agent projects. It
is a deterministic static evidence study—not a vulnerability scan or a
runtime-safety ranking.

## Preregistered corpus

The primary census contains ten deployable Agent applications at fixed commits:

- General / personal: OpenClaw, AutoGPT Classic, OpenManus
- Coding: Gemini CLI, Codex, OpenHands, Cline
- Web / research: browser-use, Deep Agents, Open Deep Research

Four repositories form a separate adapter-calibration layer:

- OpenAI Agents SDK
- Google ADK samples
- CrewAI
- n8n AI starter kit

Magentic-UI is the only preregistered alternate and may replace a primary sample
only if license or archive status invalidates that sample before results are
viewed. Static unsupported status remains a result; it is not a replacement
condition.

## Current publication state

| Gate | Current public state |
|---|---:|
| Registered repositories | 14 |
| Fixed commit SHAs | 14 |
| Automatically detected source candidates | 6 |
| Human-approved source maps | 0 |
| Publishable results | 0 |

These numbers describe workflow state, not project safety. **Not found does not
mean absent.** Unsupported and failed cases remain visible and stay in the final
denominator.

## What the browser publishes now

- immutable repository and historical-corpus locks
- pinned snapshot metadata and candidate scan scopes
- JSON, JSONL, and CSV prepublication status projections
- a SHA-256 artifact manifest
- explicit status for all preregistered samples

The public status data is an inspection projection. Raw reports, SARIF, complete
Capability Locks, and undisclosed evidence are not part of the prepublication
bundle.

## Claim and vocabulary boundary

The report uses **static risk signal**, **coverage gap**, and **review gap**. It
does not publish a composite risk score, project leaderboard, “vulnerability
rate,” “safety rate,” or “most dangerous Agent” claim.

A static `passed` decision does not mean runtime safety.
`insufficient_evidence` does not mean a project is unsafe. Purpose alignment is
reported as `confirmed_mismatch`, `aligned_on_available_evidence`,
`needs_context`, or `unassessable`—never `safe`.

## What must happen before findings are published

1. Two reviewers approve each deployable subproject, source map, and purpose source.
2. A pinned, qualified engine runs the primary and `--no-heuristics` scans twice.
3. Two independent reviewers blind-label purpose and alignment; a third human adjudicates disagreements.
4. Named findings receive a ten-business-day maintainer fact-check window.
5. Public artifacts pass schema, reproducibility, privacy, disclosure, and hash gates.

The reproduction command shown on each browser card is intended to run from an
[Agents Shipgate repository](https://github.com/ThreeMoonsLab/agents-shipgate)
checkout. The downloadable catalog is the public inspection copy; reproduction
remains gated until the corresponding source map and engine decisions are
approved.

## Historical evidence line

The existing merged-PR corpus contains 361 ingestion rows normalized to 321
unique PR URLs. The unique-PR count is the analysis denominator; 361 is retained
only as data lineage. The same frozen engine will replay the corpus, with blind
human review of engine-engaged PRs and 15 seeded trigger-skip negative controls.

Five cases are preregistered for explanation, not new prevalence estimates:
Stripe AI #232, CrewAI examples #169, ADK samples #1975, OpenAI Agents Python
#3461, and Goose #9637.

## Follow the public artifact

- [Website PR and current preview](https://github.com/ThreeMoonsLab/web/pull/44)
- [Canonical study browser after publication](https://threemoonslab.com/research/agent-tool-surface-study-2026/)
- [Catalog lock](https://threemoonslab.com/research/agent-tool-surface-study-2026/catalog.lock.json)
- [Historical-corpus lock](https://threemoonslab.com/research/agent-tool-surface-study-2026/historical-corpus.lock.json)
- [Prepublication JSON](https://threemoonslab.com/research/agent-tool-surface-study-2026/study-results.json)
- [Artifact hashes](https://threemoonslab.com/research/agent-tool-surface-study-2026/artifact-manifest.json)

The browser is intentionally `noindex` and excluded from the site sitemap until
the publication gates are complete.
