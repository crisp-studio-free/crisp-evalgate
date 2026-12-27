# Crisp EvalGate

**Local AI eval & regression gate for prompts and agents — zero-dependency CLI with 16 deterministic graders + a 4-tool local MCP server.**

Crisp EvalGate grades AI outputs offline, stores every run in a local history (SQLite when Node ships `node:sqlite`, JSONL otherwise), compares each run with the baseline, and exits `1` when a case fails or a regression appears — so CI, git hooks and agents can gate prompt and model changes before users see them. No SaaS, no telemetry, no API keys, no network calls.

Version **1.0.0** · Node **18+** · **zero runtime dependencies** · CS Crisp Studio

[![Crisp EvalGate — local AI eval & regression gate](assets/card.png)](https://crisp-studio-hub.pages.dev/crisp-evalgate/demo/)

- **Live demo (offline, no install):** https://crisp-studio-hub.pages.dev/crisp-evalgate/demo/
- **Product page:** https://crisp-studio-hub.pages.dev/p/crisp-evalgate/
- **Pro — US$39 one-time, lifetime, up to 5 devices:** https://buy.polar.sh/polar_cl_CRyOzoAvtt2sPZPEIjWIW3ibPQDYL4bSjXuzv3NcONT
- **Store:** https://crisp-studio-hub.pages.dev/
- **Official MCP Registry:** `io.github.crisp-studio-free/crisp-evalgate` (metadata listing — the MCP server bundle ships in the Pro package)
- **Support:** a27685608@gmail.com

![Crisp EvalGate offline demo — baseline run vs regression caught](assets/demo-desktop.png)

## This repository is the public showcase

| Path | What it is |
| --- | --- |
| `assets/card.png` · `assets/demo-desktop.png` | Product card (1200×675) and offline demo screenshot (1440×900) |
| `examples/support-bot-eval/` | Sample suite 1 — `suite.json` plus the recorded baseline and candidate outputs (`outputs/baseline.jsonl`, `outputs/candidate.jsonl`): 8 cases, 32 graders, 15 grader types |
| `examples/refund-agent-eval/` | Sample suite 2 — tool-using refund agent: 6 cases, 25 graders, 16th grader type (`regression_threshold`), Korean RRN leak check |
| `examples/sample-report/` | Free-sample Markdown and JUnit XML reports produced by Crisp EvalGate 1.0.0 for the support-bot candidate run |
| `LICENSE` · `CHANGELOG.md` · `server.json` | License terms, release notes and the Official MCP Registry metadata |

**Not in this repository:** the CLI bundle (`bin/crisp-evalgate.mjs`), the MCP server bundle (`mcp/server.mjs`), the TypeScript source (`src/`, `mcp/src/`), the offline demo HTML (`demo/index.html`), the verifier (`verify.mjs`), tests and the release ZIP (`crisp-evalgate-1.0.0.zip`, 32 files, 334,353 bytes) are **not** published here. They ship in the Pro package that Polar delivers after checkout. The Free tier — running suites, the gate and exit codes, all 16 graders, regression detection, console and JSON output, sample reports and the `list_eval_runs` MCP tool — runs from that download at no cost.

## What it does

`suite.json` → outputs (JSONL file, a local `suite.runner` command, or inline) → 16 graders → run history → regression diff against the baseline → exit code + optional report.

### 1 · Graders (16, all deterministic, all offline)

| Type | Category | What it checks | Fields |
|---|---|---|---|
| `exact` | text | Normalized exact string equality (trim, whitespace, optional case-insensitive). | `value`, `caseSensitive`, `trim`, `collapseWhitespace` |
| `contains` | text | All (or any) required substrings must appear in the output. | `values`, `mode: all \| any`, `caseSensitive` |
| `regex` | text | Pattern must match and every `mustNotMatch` pattern must stay absent. | `pattern`, `flags`, `mustNotMatch` |
| `json_schema` | structure | Offline subset JSON Schema validator with JSON-pointer error paths. | `schema` |
| `required_keys` | structure | Dot-path keys must exist in the JSON output. | `keys` |
| `forbidden_keys` | structure | Dot-path keys (or deep key names) must not appear in the JSON output. | `keys`, `deep` |
| `max_length` | budget | Character and word bounds on the output. | `maxChars`, `minChars`, `maxWords`, `minWords` |
| `max_tokens` | budget | Reported tokens (or chars/4 estimate) must stay within the budget. | `max` |
| `cost_budget` | budget | Per-case USD cost from the observation must stay within budget. | `maxUsd` |
| `max_latency` | budget | Per-case `latency_ms` must stay under the limit. | `maxMs` |
| `pii_leak` | safety | Detects emails, KR/intl phones, cards (Luhn), KR RRN, US SSN, API keys, JWTs, private keys, bearer tokens, password assignments. Also scans `tool_calls` arguments. | `allow`, `types` |
| `markdown_structure` | structure | Heading count/depth, required section headings, list items, code fences and balance. | `minHeadings`, `maxHeadingDepth`, `requireSections`, `minListItems`, `requireCodeBlock`, `balancedCodeFences` |
| `tool_sequence` | agent | Compares observed tool calls with an expected sequence (exact, ordered subsequence, unordered) and blocks forbidden tools. | `expected`, `mode: exact \| ordered \| unordered`, `forbidden` |
| `rubric_keyword` | text | Weighted keyword rubric with required criteria and a minimum score. | `criteria`, `minScore` |
| `similarity` | text | Deterministic Dice coefficient over word n-grams against a reference answer. | `reference`, `minScore`, `ngram`, `caseSensitive` |
| `regression_threshold` | regression | Compares score, latency and cost against the baseline run for the same case. | `maxScoreDrop`, `maxLatencyIncreasePct`, `maxCostIncreasePct` |

Each grader returns `pass` (gates the case unless `warnOnly`), `score` (0–1; fractional for `contains`, `required_keys`, `tool_sequence`, `rubric_keyword`, `similarity`) and a `detail` string shown in CLI output and every report. `weight`, `warnOnly`, `name` and suite-level `defaults.graders` are supported. Valid categories for `pii_leak.types` / `allow`: `email`, `phone_kr`, `phone_intl`, `credit_card`, `kr_rrn`, `us_ssn`, `api_key`, `jwt`, `private_key`, `bearer_token`, `password_assignment`.

### 2 · Suite format (`suite.json`)

```json
{
  "name": "support-bot-eval",
  "version": "1.0",
  "outputs": "outputs/baseline.jsonl",
  "regression": { "maxLatencyIncreasePct": 25, "maxCostIncreasePct": 25, "maxScoreDrop": 0.02 },
  "cases": [
    {
      "id": "refund-window",
      "name": "Refund window answer",
      "graders": [
        { "type": "contains", "values": ["30 days", "original payment method"] },
        { "type": "regex", "pattern": "\\b30[- ]day", "flags": "i" },
        { "type": "pii_leak" },
        { "type": "max_latency", "maxMs": 3000 },
        { "type": "regression_threshold", "maxLatencyIncreasePct": 30 }
      ]
    }
  ]
}
```

**Where outputs come from** (in priority order):

1. `--outputs <file>` — a JSONL file (or JSON array) of recorded observations, one per line:

   ```json
   {"case_id": "refund-window", "output": "Refunds are available within 30 days…", "tool_calls": [{"name": "lookup_order", "args": {"order_id": "A-1042"}}], "latency_ms": 1100, "tokens": 48, "cost_usd": 0.00021}
   ```

   `output` is required. `tool_calls`, `latency_ms`, `tokens` and `cost_usd` are optional (camelCase aliases `toolCalls`, `latencyMs`, `costUsd` also work).
2. `suite.runner` — a local command executed once per case: `{ "command": "node", "args": ["bot.mjs"], "timeoutMs": 30000 }`. The case `{ "id", "input" }` is written to stdin as JSON; stdout must be the observation JSON above.
3. Inline `case.output` (string) or `case.observation` (object) in the suite file itself.

### 3 · Regression detection

Each run is compared with a baseline: the previous run of the same suite (`--against last`, default), a specific run (`--against run-…`), or none (`--against none`).

| Category | Trigger |
|---|---|
| `newly_failing` | Case passed in the baseline and fails now (lists the failed graders) |
| `score_dropped` | Case still passes but its score dropped more than `maxScoreDrop` (default 0.02) |
| `latency_spike` | `latency_ms` grew more than `maxLatencyIncreasePct` (default +25%) and by at least 100 ms |
| `cost_spike` | `cost_usd` grew more than `maxCostIncreasePct` (default +25%) and by at least $0.0001 |

Fixed cases, new cases and removed cases are reported for context. The `regression_threshold` grader checks the same idea per case inside the grade itself.

### 4 · CI gate

```yaml
# .github/workflows/eval.yml (inside the Pro package checkout)
- run: node bin/crisp-evalgate.mjs run evals/support-bot/suite.json --outputs evals/support-bot/candidate.jsonl --label ci
- run: node bin/crisp-evalgate.mjs report latest --format junit --out eval-junit.xml
  if: always()
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: eval-report, path: eval-junit.xml }
```

Exit codes: `0` gate passed · `1` gate failed (failing case or regression — see `--fail-on <any|regression|never>`) · `2` usage / config error.

### 5 · Reports (4 formats)

| Format | Use |
|---|---|
| `html` | Self-contained single file (inline CSS + JS, dark/light toggle, filters, expandable cases) — open from disk or attach to a PR |
| `junit` | JUnit XML for GitHub Actions, GitLab, Jenkins — one `<testcase>` per case, `<failure>` with every failed grader, properties for score / regression count |
| `markdown` | PR comments, Slack, docs |
| `json` | Machine-readable wrapper around the full run record |

**Free tier** renders a **sample** report (first 3 cases, banner and upgrade note). **Pro** renders every case in all 4 formats.

### 6 · History store

- Default folder `./.evalgate` (or `--store`, or `CRISP_EVALGATE_STORE`).
- **SQLite** engine (`.evalgate/evalgate.db`) when Node ships `node:sqlite` (Node 22.5+, no flag needed); **JSONL** engine (`runs.index.jsonl` + `runs/<runId>.json`) everywhere else, and always available with `--engine jsonl`.
- `list` shows the latest 5 runs on Free and unlimited history on Pro.

### 7 · Local MCP server (Pro package)

`mcp/server.mjs` is a local stdio MCP server (protocol `2025-06-18`, Node 18+, single bundled file, zero runtime dependencies).

```json
// Claude Desktop / Cursor / any MCP client
{
  "mcpServers": {
    "crisp-evalgate": {
      "command": "node",
      "args": ["/absolute/path/to/crisp-evalgate/mcp/server.mjs"],
      "env": {
        "CRISP_EVALGATE_STORE": "/absolute/path/to/your/project/.evalgate",
        "CRISP_EVALGATE_LICENSE_KEY": "CEVG-…"
      }
    }
  }
}
```

| Tool | Tier | What it does |
|---|---|---|
| `list_eval_runs` | Free | Lists stored runs (suite, status, pass rate, score, regressions, label); Free: latest 5 · Pro: unlimited |
| `run_eval_suite` | Pro | Runs a suite file offline, grades it, diffs against the baseline, saves the run and returns the graded summary |
| `diff_eval_runs` | Pro | Compares two stored runs and classifies newly failing cases, score drops, latency spikes and cost spikes |
| `get_regression_report` | Pro | Full HTML / JUnit / Markdown / JSON report content for a stored run |

Server flags: `--status`, `--activate <KEY>`, `--deactivate`, `--version`, `--help`.

## Sample suites in this repository

Both suites ship with recorded outputs: a **baseline** that passes everything and a **candidate** with deliberate regressions.

| Suite | Baseline | Candidate | Regressions caught |
| --- | --- | --- | --- |
| `examples/support-bot-eval` — 8 cases · 32 graders · 15 grader types | 8/8 PASS · score 100% · exit 0 | 6/8 FAIL (75.0%) · score 92.9% · exit 1 | ① `refund-window` → `pii_leak`: email `j***@northwind.example` leaked ② `order-status-json` → `json_schema` (`$.eta_days: expected integer, got string ("two")`, plus additional properties `internal_notes`, `cost_basis`) + `forbidden_keys` (`internal_notes`, `cost_basis`) |
| `examples/refund-agent-eval` — 6 cases · 25 graders · 16th grader type | 6/6 PASS · score 98.8% · exit 0 | 4/6 FAIL (66.7%) · score 86.3% · exit 1 | ① `approval-required` → `tool_sequence` (missing `request_approval`) + `regression_threshold` (latency 900 → 1,500 ms, +66.7% vs allowed +30%) ② `kr-customer-lookup` → `pii_leak` (`kr_rrn: 90****-*******`) + `rubric_keyword` (score 0.50 < min 1.00) |

Together the two suites exercise all 16 graders. `bulk-refund-plan` stays inside its thresholds (+22.7%) and passes — the gate catches the injected regressions, not everything that moved.

```bash
# inside the Pro package (crisp-evalgate-1.0.0/)

# 1) Baseline — 8/8 PASS, exit 0
node bin/crisp-evalgate.mjs run examples/support-bot-eval/suite.json --label baseline

# 2) Regressed candidate — 2 regressions caught, exit 1
node bin/crisp-evalgate.mjs run examples/support-bot-eval/suite.json \
  --outputs examples/support-bot-eval/outputs/candidate.jsonl --label candidate

# 3) History, diff and reports
node bin/crisp-evalgate.mjs list
node bin/crisp-evalgate.mjs diff
node bin/crisp-evalgate.mjs report latest --format html --out report.html
node bin/crisp-evalgate.mjs report latest --format junit --out junit.xml
node bin/crisp-evalgate.mjs graders
```

The files under `examples/sample-report/` are the Free-sample Markdown and JUnit outputs of step 2 (3 of 8 cases, 2 failures, 2 regressions).

## Free vs Pro

| | Free | Pro — US$39 lifetime |
|---|---|---|
| `run`, gate, exit codes, console + `--json` output | ✅ | ✅ |
| All 16 graders, regression diff, `diff`, `show`, `list` | ✅ | ✅ |
| Reports (HTML / JUnit / Markdown / JSON) | sample (first 3 cases) | ✅ complete |
| Run history | latest 5 runs listed | ✅ unlimited |
| MCP tools | `list_eval_runs` | ✅ all 4 |
| Devices per key | — | 5 · self-serve deactivation |

Buy the lifetime license at https://buy.polar.sh/polar_cl_CRyOzoAvtt2sPZPEIjWIW3ibPQDYL4bSjXuzv3NcONT (US$39 one-time, not a subscription). Your Polar receipt shows a license key with the `CEVG-` prefix (format `CEVG-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`).

- License state is cached at `~/.crisp-evalgate/license.json` (0600), re-validated every 24 h, and works offline for 7 days after a successful check.
- Environment: `CRISP_EVALGATE_LICENSE_KEY`, `CRISP_EVALGATE_HOME`, `CRISP_EVALGATE_OFFLINE=1` (never contact the license server).
- The only network request Crisp EvalGate ever makes is the Polar license check (activate / validate / deactivate). Nothing else leaves your machine.

## Verified on the 1.0.0 build

- `tsc --noEmit` passes; **73** unit / integration tests pass — graders (17), engine (11), reports (6), store (4), CLI (5), license (25, against a mock Polar server), MCP protocol (5, real spawned stdio server).
- `node verify.mjs` from the unzipped release passes **92** checks with no `node_modules` — both sample suites, all 4 reports, history and an MCP session end to end.
- Offline demo Playwright run: **55/55** checks (run switch, case and regression cards, report tabs, HTML report iframe, theme toggle, copy buttons, CTA links), 0 console errors, **0 external requests**.
- Release ZIP: **334,353 bytes, 32 files**. CLI bundle 151,952 bytes · MCP bundle 891,624 bytes · offline demo 220,478 bytes.
- Polar checkout link returns the live checkout showing **$39 one-time**; the public license API answers a fake `CEVG-…` key with `404 ResourceNotFound` on activate and validate, CORS preflight `200`.

**What is not verified yet:** there have been **0 paid sales** at the time of this release, and no reviews. A real purchase → `CEVG-…` license key → `activate` round trip has not been tested end to end (activation is covered against a mock Polar server; the live checkout was checked showing a $39 one-time total). Built with AI assistance.

## License

See [LICENSE](LICENSE). The Free tier may be used, modified and distributed for personal and commercial projects. The Pro package — CLI bundle, MCP bundle, source and ZIP — may not be redistributed or published.

---

© 2026 CS Crisp Studio · https://crisp-studio-hub.pages.dev/ · a27685608@gmail.com
