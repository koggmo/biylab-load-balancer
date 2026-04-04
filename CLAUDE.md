# CLAUDE.md

## Project Overview

biylab-load-balancer is a unit of the [biylab](https://github.com/koggmo/biylab) project. Students build L4 and L7 load balancers from scratch to learn load balancing algorithms, health checks, and traffic distribution.

## Module

- Python package: `load_balancer`
- Source: `python/src/load_balancer/`
- Tests: `python/tests/`

## Setup

```bash
cd python
uv sync
```

## Run

```bash
cd python
uv run python -m load_balancer
```

## Test

```bash
cd python
uv run pytest
```

## Lint

```bash
cd python
uv run ruff check .
uv run ruff format --check .
```

## Conventions

- README and documentation: English
- Commit messages: [Conventional Commits](https://www.conventionalcommits.org/)
- Primary implementation language: Python
- Directory structure: `python/src/load_balancer/`
- Branch strategy: GitHub Flow -- feature branches from `main`, squash merge via PR
- Branch naming: `feat/`, `fix/`, `docs/`, `refactor/` prefixes
- `main` is protected: PR required, CI must pass, review required
