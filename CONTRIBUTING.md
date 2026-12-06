# Contributing

Thanks for helping build noCap. This guide covers how to set up, what to run before a PR, and how we review.

## Set up locally

See the [Development section of the README](README.md#development) for the full walkthrough (Python 3.10+, Node 20+, venv, frontend deps, `npm run desktop:dev`). In short:

```bash
git clone https://github.com/fatihserhatturan/noCap.git
cd noCap
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,separator]"
cd frontend && npm install && cd ..
```

## Picking an issue

- Issues labelled [`good first issue`](https://github.com/fatihserhatturan/noCap/labels/good%20first%20issue) are the easiest entry points.
- Comment on the issue to get it assigned to you, and keep one issue per PR.
- Have a question or an idea? Use [Discussions](https://github.com/fatihserhatturan/noCap/discussions).

## House rules (from CODE_QUALITY.md)

- Files stay under 200 lines; one responsibility per module.
- Stable public contracts: don't change exported signatures without discussion.
- See [CODE_QUALITY.md](CODE_QUALITY.md) for the full rules.

## Checks before opening a PR

```bash
python3 -m pytest
python3 scripts/check_line_limits.py
cd frontend && npm run typecheck
```

(README also documents `python3 -m unittest -q` and `cd frontend && npm run build`.)

## Pull requests

- Describe what changed and how you tested it.
- Keep changes small and focused.
- AI-assisted work is welcome if it is disclosed in the PR description and you have tested it yourself.
