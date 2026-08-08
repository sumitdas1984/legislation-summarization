# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

End-to-end legislation summarization pipeline: fine-tune a Hugging Face **BART** model (`facebook/bart-large-cnn`) on the **FiscalNote BillSum** dataset, evaluate with ROUGE, deploy to **Amazon SageMaker**, and expose inference through a **FastAPI** service. Project rationale, dataset, and full feature breakdown live in `docs/project-overview.md` and `docs/project-plan.md` — read those first before making architectural decisions.

## Development Environment

- **Python:** 3.13 (pinned via `.python-version`)
- **Package manager:** [uv](https://docs.astral.sh/uv/) — single source of truth is `pyproject.toml`
- **Lockfile / virtualenv:** `.venv/` (gitignored)

Common commands:

```bash
uv sync                        # install/sync dependencies from pyproject.toml + lockfile
uv add <pkg>                   # add a runtime dependency
uv add --dev <pkg>             # add a dev/test dependency
uv run python -m <module>      # run a module inside the project venv
uv run pytest                  # run tests (once a test framework is added)
uv run ruff check .            # lint (once ruff is added)
uv run ruff format .           # format (once ruff is added)
```

There is no source code, test suite, or CI yet — the repo is at the foundation stage (Feature 1 of the project plan). When adding the first module, create the package under a top-level `src/` (or package root) and wire it up via `[project]` / `[project.scripts]` in `pyproject.toml`.

## Planned Architecture

The project plan defines seven features in execution order. Each maps roughly to one subsystem; respect the ordering when scaffolding so dependencies flow correctly.

1. **Project Foundation** — uv project, package layout, dev tooling (current state).
2. **Data Preparation** — BillSum loading, preprocessing, tokenization, train/eval splits. Likely an entry point like `python -m <pkg>.data prepare` that writes processed datasets to disk (and/or S3).
3. **Model Development** — BART fine-tuning loop with HF `Trainer` / `Accelerate`. Outputs checkpoints to a local `models/` dir (gitignored) and/or S3.
4. **Model Evaluation** — ROUGE scoring (`rouge_score` / `evaluate`) + qualitative sampling. Reads checkpoints from Feature 3, writes a report.
5. **Model Deployment** — SageMaker inference: model artifact packaging, custom inference container (Docker), endpoint bring-up. Artifacts belong in a `deploy/` directory.
6. **API Development** — FastAPI service wrapping the deployed model. Likely lives in its own subpackage with `app.main:app` as the ASGI entrypoint.
7. **Documentation & Demo** — diagrams, deployment guide, demo app, walkthrough video.

When in doubt about where a new file belongs, match it to the feature it serves and colocate related code (training scripts near the model code, inference code near the API).

## Conventions

- Keep the dataset, model weights, and `.venv` out of git — they should already be covered by `.gitignore`; extend it if you add new large artifacts (checkpoints, caches, SageMaker outputs).
- Configuration that differs between local and AWS (region, S3 buckets, endpoint names) should go in environment variables, not hard-coded constants.
- Prefer Hugging Face `datasets` / `transformers` APIs over re-implementing tokenization or training loops.
