# GitHub Actions CI

**When to use:** any repo hosted on GitHub. Default CI platform.
**Type:** feature

## Idea

One workflow at `.github/workflows/ci.yml` triggered on `push` to `main` and on
`pull_request` to `main`. The job shape is always the same — only the runtime
setup step changes per stack:

**checkout → setup runtime → install → lint → build → test**

## Non-negotiables

- Run on `ubuntu-latest` unless the project has a platform-specific reason
  otherwise.
- Cache the package manager's cache dir (built into `setup-node`,
  `setup-python`, `setup-go`).
- Fail the job on any step failure — no `continue-on-error` unless justified.
- Coverage threshold (70%) is enforced in the test step, not a separate job.

## Canonical Node.js sample

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run build
      - run: npm test -- --coverage
```

**Python:** `actions/setup-python@v5` → `pip install -r requirements.txt` →
`ruff check .` → `mypy .` → `pytest --cov`.
**Go:** `actions/setup-go@v5` → `go vet ./...` → `golangci-lint run` →
`go test ./... -race -cover`.
