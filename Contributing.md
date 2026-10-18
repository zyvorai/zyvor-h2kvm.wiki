# Contributing

Read `CONTRIBUTING.md` in the repo first (code of conduct, commit message format, PR checklist). The repo also has `DCO.md` and `CLA.md`; check them before opening a PR.

## Setup

```bash
git clone https://github.com/zyvorai/h2kvm.git && cd h2kvm
pip install -e ".[dev,test,full]"
```

Go (for `operator/`) is needed only for operator work; CI uses Go 1.25 and Python 3.11.

## Make targets (Makefile)

| Target | Does |
|---|---|
| `make test` / `make test-unit` | Python unit tests (`pytest tests/unit/`) |
| `make test-integration` | Integration tests |
| `make test-operator` | Go operator tests |
| `make test-coverage` | Coverage report |
| `make lint` | ruff, ruff format --check, mypy, pylint, go vet |
| `make lint-fix`, `make format` | Auto-fix / format |
| `make build` | h2kweb and operator |

Recent history shows lint gates (ruff format, mypy, pylint) are expected to be at zero.

## Release

Versions are bumped by semantic-release (`chore(release): X.Y.Z` commits update `pyproject.toml` and `h2kvm/__init__.py`).

We did not run any of these targets while writing this page.
