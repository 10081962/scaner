# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Project Overview

**Repository:** scaner
**Status:** New repository — no source code committed yet.

This document will be updated as the project takes shape. For now it captures the repository setup and conventions AI assistants should follow.

---

## Repository Structure

```
scaner/
├── CLAUDE.md          # This file — AI assistant guidance
└── (project files to be added)
```

As the project grows, this section should be updated to reflect the actual layout, e.g.:

```
scaner/
├── CLAUDE.md
├── README.md
├── src/               # Main source code
├── tests/             # Test suite
├── docs/              # Documentation
└── <build config>     # e.g. package.json, pyproject.toml, Cargo.toml, ...
```

---

## Git Workflow

### Branches

- `main` / `master` — stable, production-ready code. **Never push directly.**
- `claude/<task-id>` — feature branches created by AI assistants for individual tasks.

### Commit conventions

Use conventional commits format:

```
<type>(<scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

Examples:
```
feat(scanner): add TCP port scanner
fix(parser): handle malformed input gracefully
docs: update CLAUDE.md with build instructions
```

### Push workflow

```bash
# Create and switch to a feature branch
git checkout -b claude/<task-slug>

# Stage and commit changes
git add <files>
git commit -m "feat: <description>"

# Push (first time)
git push -u origin claude/<task-slug>
```

---

## Development Setup

> **Note:** These sections are placeholders. Update them once the tech stack is chosen.

### Prerequisites

- Document runtime version requirements here (e.g. Node ≥ 20, Python ≥ 3.11, Rust stable).
- List any external tools needed (Docker, make, etc.).

### Installation

```bash
# Clone
git clone <repo-url>
cd scaner

# Install dependencies (update command for your stack)
# npm install        # Node.js
# pip install -e .   # Python
# cargo build        # Rust
```

### Environment variables

Copy `.env.example` to `.env` and fill in the required values:

```bash
cp .env.example .env
```

Document each variable and its purpose here when the project defines them.

---

## Build

```bash
# Update with actual build command for the chosen stack
make build
# or: npm run build
# or: cargo build --release
```

---

## Testing

Run the test suite before committing:

```bash
# Update with actual test command
make test
# or: npm test
# or: pytest
# or: cargo test
```

- All tests must pass before merging.
- Aim for meaningful coverage on new code; do not lower overall coverage.
- Place tests alongside the code they cover, or in a top-level `tests/` directory — be consistent with whichever pattern the project establishes first.

---

## Linting & Formatting

Run linting and auto-format before committing:

```bash
# Update with actual commands
make lint
make fmt
# or: npm run lint && npm run format
# or: ruff check . && ruff format .
# or: cargo fmt && cargo clippy
```

CI will reject PRs that fail lint checks.

---

## Code Conventions

These conventions apply regardless of language:

### General

- Prefer clear, descriptive names over clever abbreviations.
- Keep functions and methods small and focused on a single responsibility.
- Avoid deeply nested logic — extract helpers or return early.
- Delete dead code; do not comment it out.
- Do not leave `TODO` / `FIXME` comments in merged code — open a GitHub issue instead.

### Error handling

- Handle errors explicitly; do not silently swallow them.
- Return meaningful error messages that help diagnose the problem.
- Validate inputs at system boundaries (user input, external APIs, file I/O).

### Security

- Never commit secrets, API keys, passwords, or tokens. Use environment variables.
- Sanitize any data that flows into shell commands, SQL queries, or HTML output.
- Follow least-privilege principles for file system and network access.

---

## CI / CD

> Document the pipeline when it is configured.

Typical gates that should be added:

1. Lint passes
2. Tests pass
3. Build succeeds
4. (Optional) Security scan (e.g. `trivy`, `bandit`, `cargo-audit`)

---

## AI Assistant Instructions

When working in this repository, AI assistants (Claude, etc.) should:

1. **Read this file first** to understand project conventions before making changes.
2. **Keep changes minimal and focused** — only modify what the task requires.
3. **Run tests and lint** after any code change; do not commit broken code.
4. **Update CLAUDE.md** whenever a significant new convention, tool, or workflow is established.
5. **Use the designated feature branch** (`claude/<task-id>`) for all work.
6. **Write clear commit messages** following the conventional commits format above.
7. **Never push to `main`/`master`** without an explicit pull-request review step.
8. **Prefer editing existing files** over creating new ones unless a new file is clearly needed.
9. **Avoid over-engineering** — implement the minimum required to satisfy the task.
10. **Document surprises** — if something in the codebase is non-obvious, add a brief comment or update this file.
