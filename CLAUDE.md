# CLAUDE.md — Smallstep

This file provides context for AI assistants (Claude Code, etc.) working in this repository.

## Project Overview

**Smallstep** is an application project. The repository is hosted at `github.com/isaacnachshon/smallstep`.

- **Owner**: isaacnachshon
- **Visibility**: Public
- **Default branch**: `main`
- **Description**: app smallstep

> **Note**: This repository is in its initial setup phase. Update this file as the codebase evolves.

## Repository Structure

```
smallstep/
├── CLAUDE.md          # AI assistant guidance (this file)
└── ...                # Project files to be added
```

As the project grows, update this section to reflect the directory layout (e.g., `src/`, `tests/`, `docs/`, config files).

## Development Setup

### Prerequisites

_To be documented once dependencies are established._ Common items to list here:

- Language runtime and version (e.g., Node.js 20+, Python 3.12+, Go 1.22+)
- Package manager (e.g., npm, pip, cargo)
- System dependencies
- Environment variables (document required `.env` keys without values)

### Installation

```bash
# Clone the repository
git clone https://github.com/isaacnachshon/smallstep.git
cd smallstep

# Install dependencies (update once package manager is chosen)
# npm install / pip install -r requirements.txt / go mod download / etc.
```

### Running the Application

```bash
# Start the app (update with actual command)
# npm start / python main.py / go run . / etc.
```

### Running Tests

```bash
# Run tests (update with actual command)
# npm test / pytest / go test ./... / etc.
```

### Linting & Formatting

```bash
# Lint (update with actual command)
# npm run lint / ruff check . / golangci-lint run / etc.

# Format (update with actual command)
# npm run format / ruff format . / gofmt -w . / etc.
```

## Key Conventions

### Git Workflow

- Default branch: `main`
- Create feature branches off `main` with descriptive names
- Write clear, concise commit messages that explain **why**, not just what
- Keep commits focused — one logical change per commit

### Code Style

_To be documented once the tech stack is established._ Include:

- Formatting tool and configuration (e.g., Prettier, Black, gofmt)
- Linting rules and configuration
- Naming conventions (files, variables, functions, classes)
- Import ordering conventions

### Testing

_To be documented once the testing framework is chosen._ Include:

- Test framework and runner
- Test file naming and location conventions
- Coverage requirements
- How to run specific test subsets

## Architecture

_To be documented as the application takes shape._ Describe:

- High-level architecture (monolith, microservices, serverless, etc.)
- Key modules/packages and their responsibilities
- Data flow and state management approach
- External dependencies and integrations
- Database schema or data model overview

## CI/CD

_To be documented once CI/CD pipelines are configured._ Include:

- CI platform (GitHub Actions, etc.)
- Pipeline stages (lint, test, build, deploy)
- Required checks before merging
- Deployment targets and process

## AI Assistant Guidelines

When working in this repository:

1. **Read this file first** before making changes
2. **Run tests** after making changes (once tests exist)
3. **Follow existing patterns** — match the style of surrounding code
4. **Don't over-engineer** — keep changes minimal and focused on the task
5. **Update this file** when adding new tools, conventions, or architectural decisions
6. **Never commit secrets** — no API keys, tokens, passwords, or credentials in code
7. **Prefer editing existing files** over creating new ones when possible
