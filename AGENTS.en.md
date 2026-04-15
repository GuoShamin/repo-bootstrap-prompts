# Repository Guidelines

## Goal

This repository stores repository-bootstrap prompt standards rather than application code.

## Agent Quick Start

If a user hands this repository URL to an agent, the agent should usually:

1. read `README.md`
2. read `AGENTS.md`
3. open `prompts/create-public-agent-friendly-repo.prompt.md`
4. use the short prompt variant only if the user wants a faster reusable version

## Key Files

- `prompts/create-public-agent-friendly-repo.prompt.md`: main production prompt
- `prompts/create-public-agent-friendly-repo.short.prompt.md`: short prompt
- `examples/sample-request.md`: example request
- `README.md`: Chinese default homepage
- `README.en.md`: English companion homepage

## Editing Rules

1. Keep prompts short, clear, and copyable.
2. Do not turn the prompt into an essay.
3. Update the main prompt first, then sync the short prompt and examples.
4. Prefer reusable principles over one-off repository-specific rules.
