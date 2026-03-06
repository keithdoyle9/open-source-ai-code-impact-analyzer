# PRD: Open-Source AI Code Impact Analyzer

## 1. Executive Summary

### Problem Statement
AI coding tool adoption is high, but most organizations cannot objectively determine whether AI-generated code improves or degrades delivery outcomes, quality, and developer experience. Teams using Claude and Codex need an open, evidence-based system that links AI attribution to code quality and DORA outcomes without relying on vendor black-box metrics.

### Proposed Solution
Build an open-source, Go-based AI code impact analyzer delivered first as a CLI and GitHub Action, with MCP self-reporting integration in v1.1 and dashboard consumption in v2.0 via MCP Apps UI extension rendering in compatible Claude/ChatGPT clients. The system measures AI vs. human contribution, code survival, quality deltas, review burden, and DORA impact through deterministic pipelines and structured reports.

### Success Criteria
- `>= 90%` line-level attribution coverage on analyzed pull requests with confidence scores attached to all attributed segments.
- `>= 85%` attribution precision and `>= 80%` attribution recall on a labeled benchmark set combining self-reported and heuristic cases.
- `<= 5 minutes` p95 end-to-end analysis time per PR for repositories up to 1M LOC in GitHub Action mode.
- `<= 2%` variance between automated and manually validated 30/60/90-day code survival calculations.
- `>= 70%` weekly retention in pilot repositories that actively use Claude/Codex workflows.

## 2. User Experience & Functionality

### User Personas
- **Maintainer Using Claude/Codex:** Needs pre-merge evidence that AI-assisted changes are safe, maintainable, and likely to persist.
- **Engineering Leader/DevEx Owner:** Needs trend-level signals showing whether AI adoption improves throughput without harming stability.
- **Repository Administrator:** Needs automated policy gates and auditable reports in pull request workflows.

### User Stories
- **US-1:** As a maintainer using Claude or Codex, I want to run a local CLI analysis before opening a PR so I can detect quality or risk regressions early.
- **US-2:** As a repo admin, I want a GitHub Action that comments structured AI impact metrics on every PR so reviewers can make evidence-based decisions.
- **US-3:** As an engineering leader, I want longitudinal AI-vs-human quality and DORA trend data so I can evaluate whether AI is helping or hurting delivery.
- **US-4:** As an AI-agent workflow owner, I want optional self-reporting in later phases so attribution accuracy improves beyond heuristics.

### Acceptance Criteria
- **AC-1 (US-1):** CLI command returns machine-readable JSON plus Markdown summary containing attribution, quality deltas, review burden, and outcome indicators.
- **AC-2 (US-2):** GitHub Action posts PR comment with pass/fail gates driven by configurable thresholds (`max_review_burden_ratio`, `min_survival_score`, `max_batch_size`).
- **AC-3 (US-2):** Action output includes artifact links and stable JSON schema version for downstream processing.
- **AC-4 (US-3):** Trend reports support 30/60/90-day survival windows and DORA segmentation by AI-assisted vs non-AI-assisted changes.
- **AC-5 (US-4):** v1.1 self-reporting interface ingests Claude/Codex attribution payloads while preserving compatibility with heuristic fallback.

### Non-Goals
- Building a full hosted SaaS analytics platform in MVP.
- Using AI impact metrics for individual employee performance ranking.
- Supporting non-GitHub SCM/CI providers in MVP.
- Shipping IDE plugin experiences in MVP.

## 3. AI System Requirements (If Applicable)

### Tool Requirements
- **Runtime/Stack:** Go-only implementation across ingestion, analysis, and reporting.
- **MVP Delivery Surfaces:** CLI + GitHub Action.
- **v1.1 Delivery Surface:** MCP self-reporting endpoint for AI agents.
- **v2.0 Delivery Surface:** MCP Apps UI extension components for rendering metric cards/charts in Claude/ChatGPT clients that support MCP Apps.
- **Core CLI Contracts:**
  - `aica analyze --repo <path> --base <sha> --head <sha> --format json|md`
  - `aica pr --repo <path> --pr <number> --format json|md`
  - `aica trend --repo <path> --window 30d|60d|90d --segment ai|human|all`
  - `aica gate --report <path> --config <path>`
- **GitHub Action Interface:**
  - Inputs: `repo_token`, `pr_number`, `base_ref`, `head_ref`, `config_path`, `fail_on_threshold`.
  - Outputs: `report_path`, `summary_markdown`, `gates_passed`, `schema_version`.
- **Canonical JSON Report Schema:**
  - `metadata`: repo, PR, commit range, analyzed_at, tool_version.
  - `attribution`: ai_lines, human_lines, unknown_lines, confidence_distribution, method_breakdown.
  - `quality_delta`: churn_rate, duplication_delta, static_issue_delta, mutation_score_delta.
  - `dora_impact`: lead_time_delta, deployment_frequency_trend, change_failure_risk, rework_rate.
  - `review_burden`: predicted_review_minutes, review_burden_ratio, batch_size_metrics.
  - `code_survival`: survival_30d, survival_60d, survival_90d.
  - `recommendations`: prioritized actions with expected impact/confidence.
- **v2.0 UI Output Contract:** Emit chart/card-ready payload objects derived from the canonical JSON report schema; canonical JSON remains the source of truth for all consumers.
- **Attribution Strategy:** Agent self-reporting (v1.1) as primary signal; heuristics and git metadata as fallback.

### Evaluation Strategy
- Build a labeled evaluation corpus from historical PRs with known AI/human provenance.
- Measure attribution precision/recall by mode (self-reported vs heuristic).
- Validate code survival metrics against manual sample audits at defined intervals.
- Track false positive/negative rates for policy gates and review burden alerts.
- Run reproducibility checks to guarantee deterministic output for identical inputs.

## 4. Technical Specifications

### Architecture Overview
- **Collector Layer:** Pulls git history, diffs, PR metadata, and CI outcomes.
- **Normalizer Layer:** Produces canonical commit/PR event model.
- **Attribution Engine:** Merges self-report signals (v1.1+) with heuristics and confidence scoring.
- **Quality Engine:** Computes churn, duplication, static-analysis deltas, and mutation-oriented quality signals.
- **Outcome Engine:** Computes DORA-aligned metrics, review burden, and batch size effects.
- **Report Engine:** Emits JSON and Markdown artifacts for CLI/Action/MCP consumers.

Data flow:
1. User or CI invokes CLI/Action with commit or PR context.
2. Collector ingests repository and GitHub metadata.
3. Engines compute attribution, quality, and outcome metrics.
4. Gate evaluation applies configured thresholds.
5. Report artifacts are produced and published.

### Integration Points
- **Source Control/CI (MVP):** GitHub APIs and git repository data.
- **MCP (v1.1):** Agent self-report endpoint for Claude/Codex contribution payloads.
- **MCP Apps UI Extension (v2.0):** Compatibility with MCP Apps UI extension spec for in-chat dashboard and chart rendering in supporting clients.
- **Quality Tooling:** Static-analysis and mutation-testing result ingestion from existing CI artifacts.
- **Observability:** Structured metrics/events for analysis latency, confidence drift, and gate outcomes.

### Security & Privacy
- Do not collect keystrokes, prompts, or full model conversations by default.
- Hash or pseudonymize developer identifiers in persistent artifacts.
- Support retention controls for raw attribution events and generated reports.
- Redact secrets from logs/artifacts and enforce least-privilege GitHub tokens.
- Publish transparent schema and calculation logic to avoid opaque scoring.

## 5. Risks & Roadmap

### Phased Rollout
- **MVP:** Go CLI + GitHub Action with attribution (heuristic), quality deltas, code survival metrics, review burden metrics, and DORA-aligned reporting.
- **v1.1:** MCP self-reporting integration for Claude/Codex, improved attribution confidence calibration, and richer agent-facing outputs.
- **v2.0:** Dashboard/Grafana-ready data products, MCP Apps UI extension rendering for in-chat dashboards in supporting Claude/ChatGPT clients, multi-provider connectors, and advanced longitudinal benchmarking.

### Technical Risks
- **Attribution reliability risk:** Heuristic-only attribution may misclassify AI vs human code.
  - Mitigation: confidence scoring, transparent method breakdown, and self-report-first evolution in v1.1.
- **Metric misuse risk:** Consumers may interpret metrics as employee surveillance signals.
  - Mitigation: explicit policy guidance, team-level defaults, and non-goal constraints.
- **Scale/performance risk:** Large monorepos can inflate processing time and resource usage.
  - Mitigation: incremental analysis, caching, and bounded evaluation windows.
- **Provider dependency risk:** GitHub API limits/outages can interrupt analysis jobs.
  - Mitigation: retries, backoff, local fallback modes, and partial-report semantics.
- **MCP Apps spec/client variability risk:** MCP Apps UI extension behavior may vary by client implementation.
  - Mitigation: capability detection and graceful fallback to JSON/Markdown report outputs.
- **Data sensitivity risk:** Repository metadata and CI artifacts may include confidential context.
  - Mitigation: strict redaction, retention controls, and least-privilege auth.
