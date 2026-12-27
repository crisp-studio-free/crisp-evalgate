# Changelog

## 1.0.0 — 2026-12-27

First public release.

- Zero-dependency CLI `crisp-evalgate` (Node 18+ ESM, single-file bundle): `run`, `report`, `list` / `history`, `show`, `diff`, `graders`, `status`, `activate`, `deactivate`
- 16 deterministic offline graders: `exact`, `contains`, `regex`, `json_schema` (subset validator), `required_keys`, `forbidden_keys`, `max_length`, `max_tokens`, `cost_budget`, `max_latency`, `pii_leak` (email, KR/intl phone, card + Luhn, KR RRN, US SSN, API keys, JWT, private key, bearer token, password assignment), `markdown_structure`, `tool_sequence` (exact / ordered / unordered / forbidden globs), `rubric_keyword`, `similarity` (word n-gram Dice), `regression_threshold`
- Run history with automatic engine selection — `node:sqlite` (`evalgate.db`) when the runtime ships it, JSONL fallback (`runs.index.jsonl` + `runs/<id>.json`) everywhere else; `--engine auto|sqlite|jsonl`
- Baseline regression diff: newly failing cases (with failed graders), score drops, latency spikes, cost spikes, fixed / new / removed cases; per-suite thresholds
- CI gate: exit `0` pass · `1` failing case or regression (`--fail-on any|regression|never`) · `2` usage or config error
- 4 report formats: self-contained HTML, JUnit XML, Markdown, JSON (Free: 3-case sample · Pro: complete)
- 2 sample suites with recorded outputs: `examples/support-bot-eval` (2 injected regressions) and `examples/refund-agent-eval` (2 injected regressions incl. `tool_sequence` + `regression_threshold`)
- Local stdio MCP server (`mcp/server.mjs`, MCP 2025-06-18, zero runtime deps): `list_eval_runs` (Free), `run_eval_suite`, `diff_eval_runs`, `get_regression_report` (Pro)
- Polar license keys `CEVG-…` (5 activations per key, self-serve deactivation, 24h revalidation cache, 7-day offline grace)
- Single-file offline interactive demo (`demo/index.html`) — baseline vs regression-caught runs, report tabs, graders, quick start
- Standalone verifier (`node verify.mjs`)
