# Legislation Summarization

End-to-end NLP pipeline that generates concise summaries of legislative documents. We fine-tune Hugging Face **BART** (`facebook/bart-large-cnn`) on the **FiscalNote BillSum** dataset and serve it through **Amazon SageMaker** behind a **FastAPI** service.

> **Status:** Project Foundation (Feature 1 of 7). See [GitHub issues](https://github.com/sumitdas1984/legislation-summarization/issues/1) for the live backlog.

---

## Why

Legislative documents are long, formal, and hard to read. Lawyers, policy staff, journalists, and citizens need to know what a bill actually changes without wading through hundreds of pages. This project fine-tunes a transformer on expert-written BillSum summaries so a model can produce legally faithful, abstractive summaries on demand.

For the full background, see [`docs/project-overview.md`](docs/project-overview.md).

---

## Tech Stack

- **Language:** Python 3.13
- **Package manager:** [uv](https://docs.astral.sh/uv/)
- **Model:** `facebook/bart-large-cnn` (Hugging Face Transformers)
- **Dataset:** [FiscalNote BillSum](https://huggingface.co/datasets/FiscalNote/billsum)
- **Deployment:** Docker on Amazon SageMaker (S3 + ECR + real-time endpoint)
- **API:** FastAPI

---

## Quickstart

```bash
git clone https://github.com/sumitdas1984/legislation-summarization.git
cd legislation-summarization
uv sync
```

Then explore the codebase and the issue tracker:

- `docs/` — project background, plan, and architecture
- `docs/project-plan.md` — the seven-feature breakdown
- [Epic #1](https://github.com/sumitdas1984/legislation-summarization/issues/1) — the parent tracking issue
- [`CLAUDE.md`](CLAUDE.md) — guidance for Claude Code (and humans) working in this repo

Run a single test once Story 1.3 (Configure development environment) lands:

```bash
uv run pytest
```

> No model, API, or AWS deployment is wired up yet. The FastAPI service, SageMaker endpoint, and demo app are tracked under [Feature 6](https://github.com/sumitdas1984/legislation-summarization/issues/7) and [Feature 7](https://github.com/sumitdas1984/legislation-summarization/issues/8).

---

## Architecture

The pipeline has five layers, each tied to a feature in the project plan:

```
BillSum ─▶ preprocess ─▶ tokenize ─▶ fine-tune BART ─▶ eval (ROUGE) ─▶ final model
                                                                          │
                                                                          ▼
                                          Docker image ─▶ ECR ─▶ SageMaker endpoint
                                                                          │
                                                                          ▼
                                                              FastAPI ─▶ Demo app
```

The architecture doc (`docs/architecture.md`) is part of [Story 7.1](https://github.com/sumitdas1984/legislation-summarization/issues/33) and will be added with Feature 7.

---

## Project Plan

Seven features are tracked top-down from the epic:

| # | Feature | Stories | Status |
|---|---|---|---|
| 1 | Project Foundation | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+1) | open |
| 2 | Data Preparation | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+2) | open |
| 3 | Model Development | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+3) | open |
| 4 | Model Evaluation | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+4) | open |
| 5 | Model Deployment | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+5) | open |
| 6 | API Development | [4 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+6) | open |
| 7 | Documentation & Demo | [5 stories](https://github.com/sumitdas1984/legislation-summarization/issues?q=is%3Aissue+is%3Aopen+label%3Astory+Story+7) | open |

See [`docs/project-plan.md`](docs/project-plan.md) for the full breakdown.

---

## Documentation

- [`docs/project-overview.md`](docs/project-overview.md) — motivation, dataset, tech stack, deliverables
- [`docs/project-plan.md`](docs/project-plan.md) — epic → features → stories
- [`docs/github-issue-template.md`](docs/github-issue-template.md) — issue template used for the tracker
- [`CLAUDE.md`](CLAUDE.md) — guidance for Claude Code operating in this repo

The deployment guide, architecture doc, evaluation report, and walkthrough video are produced by Feature 7 ([#33](https://github.com/sumitdas1984/legislation-summarization/issues/33)–[#37](https://github.com/sumitdas1984/legislation-summarization/issues/37)).

---

## Contributing

Pick a story from the issue tracker, branch off `development`, and open a PR. The template at [`docs/github-issue-template.md`](docs/github-issue-template.md) applies — fill the Scope and Acceptance Criteria, link to the parent feature, and tick the boxes before requesting review.

---

## Author

Sumit Das — [@sumitdas1984](https://github.com/sumitdas1984)
