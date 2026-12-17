# Auditable Document Workflow Automation

[![tests](https://github.com/zealxz/regulated-workflow-demo/actions/workflows/tests.yml/badge.svg)](https://github.com/zealxz/regulated-workflow-demo/actions/workflows/tests.yml)

Local-first CLI for turning `.txt`, `.md`, `.csv`, `.json`, and text-layer `.pdf` files into source-linked evidence registers, document-diff registers, audit logs, and human-review Excel workbooks.

![Auditable evidence workflow preview](artifacts/portfolio/evidence-cover.png)

[Sample Outputs](#sample-outputs) · [30s Evidence Demo](artifacts/portfolio/evidence-demo.mp4) · [30s Change-Review Demo](artifacts/portfolio/changes-demo.mp4)

![Controlled change review preview](artifacts/portfolio/changes-cover.png)

## Capabilities

- **`extract`**: parses local `.txt`, `.md`, `.csv`, `.json`, and optional text-layer `.pdf` inputs into a source-linked evidence register and review queue.
- **`diff`**: compares two local document snapshots to produce field-level change records with review priorities.
- **Structured outputs**: canonical JSON (`evidence.json`, `changes.json`) and append-only `audit.jsonl`, alongside review-ready `review_queue.csv`, `summary.md`, and formatted `.xlsx` workbooks.
- **Auditability & spreadsheet hygiene**: stable source IDs, content hashes, formula-backed Excel summaries with filters/frozen headers/data validation, and formula-injection sanitization.
- **Optional LLM summary**: disabled by default; when enabled via `--llm-summary`, sends aggregate document/change counts only.

## Sample Outputs

Generated from the repository fixtures and verified against canonical JSON in CI:

| Workflow | Artifacts |
| --- | --- |
| Evidence extraction | [`evidence.xlsx`](outputs/extract/evidence.xlsx) · [`review_queue.csv`](outputs/extract/review_queue.csv) · [`audit.jsonl`](outputs/extract/audit.jsonl) · [`summary.md`](outputs/extract/summary.md) |
| Controlled change review | [`changes.xlsx`](outputs/diff/changes.xlsx) · [`review_queue.csv`](outputs/diff/review_queue.csv) · [`audit.jsonl`](outputs/diff/audit.jsonl) · [`summary.md`](outputs/diff/summary.md) |
| Text-layer PDF extraction | [`synthetic-policy.pdf`](samples/pdf/synthetic-policy.pdf) → [`evidence.xlsx`](outputs/pdf-extract/evidence.xlsx) · [`evidence.json`](outputs/pdf-extract/evidence.json) · [`review_queue.csv`](outputs/pdf-extract/review_queue.csv) · [`audit.jsonl`](outputs/pdf-extract/audit.jsonl) · [`summary.md`](outputs/pdf-extract/summary.md) |

[![Rendered text-layer PDF evidence workbook](artifacts/proof/pdf-evidence-proof.png)](outputs/pdf-extract/evidence.xlsx)

Click the rendered workbook preview above to download [`outputs/pdf-extract/evidence.xlsx`](outputs/pdf-extract/evidence.xlsx).

## Quick Start

### Offline Canonical Outputs (Python 3.9+)

```bash
PYTHONPATH=src python3 -m regulated_workflow extract samples/new --output-dir outputs/extract
PYTHONPATH=src python3 -m regulated_workflow diff samples/old samples/new --output-dir outputs/diff
python3 scripts/verify_outputs.py outputs/extract outputs/diff --skip-workbooks
```

Or run both workflows together:

```bash
python3 scripts/run_demo.py --skip-workbooks
```

### Full Demo With Excel Workbooks (Node.js 20+)

Excel export uses lockfile-pinned `exceljs`:

```bash
npm ci
npm run test:workbooks
python3 scripts/run_demo.py
python3 scripts/verify_outputs.py outputs/extract outputs/diff
```

| Workflow | Canonical | Review & Presentation |
| --- | --- | --- |
| Extract | `evidence.json`, `audit.jsonl` | `evidence.xlsx`, `review_queue.csv`, `summary.md` |
| Diff | `changes.json`, `audit.jsonl` | `changes.xlsx`, `review_queue.csv`, `summary.md` |

## Direct CLI

```text
regulated-workflow extract INPUT --output-dir DIR [--llm-summary]
regulated-workflow diff OLD NEW --output-dir DIR [--llm-summary]
```

Install optional text-layer PDF parsing support:

```bash
python3 -m pip install '.[pdf]'
```

### Optional Counts-Only LLM Summary

Enable `--llm-summary` with any OpenAI-compatible endpoint:

```bash
export REGULATED_WORKFLOW_OPENAI_BASE_URL='https://provider.example/v1'
export REGULATED_WORKFLOW_OPENAI_API_KEY='set-in-your-secret-manager'
export REGULATED_WORKFLOW_OPENAI_MODEL='your-model'
```

Only aggregate document and change counts are transmitted; source text, field names, values, paths, and quotes stay local.

## Verification

```bash
PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src python3 -m unittest discover -s tests -v
npm ci
npm run test:workbooks
python3 scripts/run_demo.py
python3 scripts/verify_outputs.py outputs/extract outputs/diff
```

Portfolio previews and 30-second H.264 walkthroughs live under [`artifacts/portfolio/`](artifacts/portfolio/) with hashes recorded in `artifacts/portfolio/manifest.json`.

## Seven-Day Fixed-Scope Pilot

Available as a fixed-scope sprint (`$149` / `¥999` for the first two pilots):

- **7 calendar days**, up to **20 representative documents or 500 rows**
- **One workflow**: evidence extraction (`evidence.xlsx` + `review_queue.csv`) or controlled change review (`changes.xlsx` + `summary.md`)
- **Client-owned local execution**, one bounded correction round, deployment notes, and 7 days of defect support

**中文简介**：将文本型 PDF、CSV 表格与版本文档转换为带来源定位的证据台账、差异清单与人工复核队列。首两单 7 日固定范围试点定价 `¥999`（最多 20 份文档或 500 行、单流程交付、本地运行与 7 天缺陷支持）。

- [Purchase or scope via Upwork](https://www.upwork.com/services/product/development-it-a-7-day-auditable-document-workflow-automation-sprint-2092293814461481436) · [Public Scope Inquiry](https://github.com/zealxz/regulated-workflow-demo/issues/new?template=pilot-inquiry.yml)

## Scope & Boundaries

Full service terms, input/output format boundaries, platform contracting rules, and safety exclusions are documented in [`docs/service-scope.md`](docs/service-scope.md).

## License

MIT
