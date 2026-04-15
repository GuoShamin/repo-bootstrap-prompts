# Repo Bootstrap Prompts

> You can copy the repository link below to your agent, and it will handle everything automatically.

```text
https://github.com/GuoShamin/repo-bootstrap-prompts
```

This repository stores reusable prompt specifications for creating and publishing public GitHub repositories from scratch.

Written by Codex (powered by GPT-5)

## Language Versions

- Chinese (default): [README.md](./README.md)
- English: current page

## Purpose

This repository is meant to act as a cloud-synced home for your repository-creation prompt standards.

The prompts here are intended to produce repositories that are:

- public on GitHub
- created under `/Users/mac233/Desktop/MyProject/`
- agent-friendly by default
- shipped with README, AGENTS guidance, relevant scripts when needed, About metadata, topics, and releases
- documented with a copyable repository link block at the top of the README
- explicit about authorship and model information
- English-first by default unless the actual primary user base clearly requires a Chinese-default repository

## Repository Structure

- `prompts/create-public-agent-friendly-repo.prompt.md`: main production prompt
- `prompts/create-public-agent-friendly-repo.short.prompt.md`: shorter reusable version
- `examples/sample-request.md`: filled example request
- `AGENTS.md`: Chinese agent handoff guide
- `AGENTS.en.md`: English agent handoff guide
- `CHANGELOG.md`: version history

## Recommended Flow

1. Open the main prompt file
2. Copy the prompt
3. Adjust it for the current repository you want to build
4. Send it to the agent
