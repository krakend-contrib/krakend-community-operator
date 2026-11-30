# KrakenD Operator Development Instructions

## CRITICAL: Read Project State First

### Before Starting
Before making ANY changes, read [.github/PROJECT_STATE.md](.github/PROJECT_STATE.md):
- Current implementation status and architecture
- Domain patterns (two-stage gateway reconcile, per-object validation and exclusion, single-writer status, the AutoConfig pipeline)
- Architectural decisions and known issues

---

## Required Reading

1. **[.github/PROJECT_STATE.md](.github/PROJECT_STATE.md)** - Project context, architecture, domain patterns
2. **[.github/instructions/go.instructions.md](.github/instructions/go.instructions.md)** - Go coding standards

---

## Core Rules

### Research First, Never Assume
- Check existing code and tests before implementing
- Use Context7 MCP for third-party library documentation
- Never guess at function signatures or import paths

### No Incomplete Code
- **NEVER** leave TODO stubs, placeholder implementations, or "not yet implemented" code
- Every function must be fully implemented before moving on

### Dependency Injection
- Accept interfaces as parameters, return concrete types
- All external dependencies must be injectable for testing

### Test-Driven Development
Follow TDD strictly: **Red → Green → Refactor**

### Code Quality
- All code must pass `golangci-lint` with zero errors
- No `//nolint` directives without explicit user approval
- Minimum 80% test coverage required (`operator/.testcoverage.yml`)

---

## Validation (Required Before Completion)

Run from `operator/`:

```bash
go mod tidy
make lint               # golangci-lint with ../.github/.golangci.yml, zero errors required
make test               # runs manifests, generate, fmt and vet first
go test -race -coverprofile=coverage.out -covermode=atomic ./internal/... ./api/... ./cmd/...   # 80%+ coverage required
make verify-manifests   # generated CRDs, RBAC, webhook manifests and chart copies match source
make build              # produces bin/manager from ./cmd
```

---

## Project State Documentation

**You MUST maintain `.github/PROJECT_STATE.md` as working memory for this project.**

### Before Starting
- **Read `.github/PROJECT_STATE.md`** to understand the current state and architectural decisions

### During Work
Update PROJECT_STATE.md whenever:
- Implementing new features or systems
- Making architectural decisions or changes
- Discovering technical debt or issues
- Completing significant milestones
- User provides direction that affects project structure

### Required Sections
```markdown
# Project State — KrakenD Operator

## Overview
[What this application does, key characteristics]

## Implemented Systems
[Breakdown of current functionality by component]

## Architectural Decisions
[Key design choices, rationale, tradeoffs]

## Technical Debt / Known Issues
[Outstanding problems, things to fix later]
```

### Update Discipline
- Keep entries **concise but specific** (reference file paths, function names)
- Describe the current state in the present tense; edit or remove an entry when the code changes instead of appending a history log
- If PROJECT_STATE.md doesn't exist, **create it** with current project state