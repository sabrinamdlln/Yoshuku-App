# CLAUDE.md — Yoshuku-App

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Status

This repository is freshly initialized with no source files committed yet. This CLAUDE.md will be updated as the project evolves.

- **Remote**: `sabrinamdlln/Yoshuku-App`
- **Primary dev branch**: `claude/claude-md-mmf2uq96go1yuu8q-zl5OL`

---

## Git Conventions

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Claude-initiated branches: `claude/<task-id>`
- Never push directly to `main` or `master` without a PR.

### Commit Messages
Use conventional commits format:
```
<type>(<scope>): <short summary>

[optional body]
```
Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(auth): add JWT login endpoint
fix(ui): correct button alignment on mobile
docs: update CLAUDE.md with project structure
```

### Push Protocol
Always push with tracking:
```bash
git push -u origin <branch-name>
```
If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Workflow

Since the project is not yet initialized, the following section should be updated once a framework and stack are chosen.

### Recommended Setup Steps (to be completed)
1. Initialize project (e.g., `npm init`, `npx create-next-app`, etc.)
2. Add `.gitignore` appropriate to the stack
3. Configure linting and formatting (ESLint, Prettier, etc.)
4. Set up testing framework
5. Document environment variables in `.env.example`
6. Update this CLAUDE.md with actual commands

---

## For AI Assistants

### General Rules
- Always read files before editing them.
- Prefer editing existing files over creating new ones.
- Do not add unnecessary comments, docstrings, or type annotations to unchanged code.
- Do not introduce security vulnerabilities (injection, XSS, etc.).
- Keep solutions minimal — only implement what is requested.
- Do not add speculative features or premature abstractions.

### Before Making Changes
- Check the current branch matches the task's designated branch.
- Run any available lint/test commands before committing.
- Use `git status` to verify what will be committed.

### Committing
- Stage specific files by name rather than `git add -A` or `git add .`.
- Never skip hooks (`--no-verify`) unless explicitly told to.
- Always create a new commit rather than amending, unless explicitly asked to amend.

### Pull Requests
- Keep PR titles under 70 characters.
- Include a summary and test plan in the PR body.
- Always push the branch before opening a PR.

---

## Environment Variables

No environment variables are defined yet. Once added, document them here and maintain a `.env.example` file in the repository root.

---

## Testing

No test framework is configured yet. Once set up, document:
- How to run tests: `<command>`
- How to run a single test file: `<command>`
- Test file naming conventions

---

## Linting & Formatting

No linter/formatter is configured yet. Once set up, document:
- How to lint: `<command>`
- How to format: `<command>`
- Auto-fix command: `<command>`

---

## Project Structure

To be filled in once the project is scaffolded. Expected structure will follow the conventions of the chosen framework.

---

*This file should be updated whenever the project structure, tooling, or conventions change significantly.*
