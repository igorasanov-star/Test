# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

This is a newly initialized repository (`Test`). It does not yet contain application source code, build configuration, or dependencies.

## Repository Structure

```
.
├── CLAUDE.md          # AI assistant guidance (this file)
├── .gitignore
├── .claude/
│   ├── settings.json  # Impeccable design-detector hooks
│   ├── skills/impeccable/  # Impeccable design skill (24 commands)
│   └── agents/        # Impeccable helper subagents
└── .git/              # Git version control
```

## Design tooling

[Impeccable](https://github.com/pbakaus/impeccable) (v4.13.16, engine 0.1.51) is installed at project scope for Claude Code, copied from the upstream repo's `.claude/` folder. Use `/impeccable <command> <target>` (e.g. `/impeccable critique the hero`); run `/impeccable init` once there is UI code, to write `PRODUCT.md`. Hooks in `.claude/settings.json` run the detector after Edit/Write and on Stop. The launcher downloads a checksum-verified engine binary from GitHub releases into `~/.impeccable/` on first run. To update, copy a newer `.claude/` from upstream or run `npx impeccable install --providers=claude --project` (needs access to impeccable.style).

## Development Setup

No build tools, package managers, or dependencies are configured yet. When the project is initialized, update this section with:

- Language and runtime versions
- Package manager and install commands
- Environment variable requirements
- Setup steps for new contributors

## Build and Run

No build system is configured. Update this section when a build pipeline is added.

## Testing

No test framework is configured. Update this section when tests are added, including:

- Test runner command
- How to run a single test
- Test file naming conventions
- Coverage requirements

## Linting and Formatting

No linters or formatters are configured. Update this section when they are added.

## Code Conventions

Establish and document conventions here as the codebase grows:

- Naming conventions (files, variables, functions, classes)
- Directory organization patterns
- Error handling approach
- Logging practices

## Git Workflow

- **Remote:** origin points to `igorasanov-star/Test`
- Use descriptive commit messages that explain *why*, not just *what*
- Keep commits focused on a single logical change

## Key Files to Update

When adding new features or making structural changes, keep this `CLAUDE.md` file up to date so AI assistants have accurate context about the project.
