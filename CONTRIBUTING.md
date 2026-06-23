# Contributing

Thank you for helping improve the UAE Open Finance Agentic Toolkit.

## Ways to contribute

- **New skills or prompts** — Reusable skills, system prompts, or context packs that help AI agents work with the UAE Open Finance APIs
- **Bug fixes** — An out-of-date instruction, broken reference, or prompt that no longer reflects the published specifications
- **Improvements** — Clearer wording, better structure, or additional coverage for existing skills and prompts
- **Documentation** — Improvements to the README or to the documentation within a skill or prompt

## Before you start

- Check existing [issues](../../issues) to avoid duplicate work
- For significant changes (a new skill, structural refactor) open an issue first to discuss the approach

## How to submit a change

1. Fork this repository
2. Create a branch: `git checkout -b feat/consent-skill` (use a descriptive name)
3. Make your changes
4. Update [README.md](README.md) if you have added new skills, prompts, or folders
5. Open a Pull Request with a clear description of what changed and why

## Keeping content clean

- Keep prompts and skills aligned with the published [API specifications](https://github.com/Nebras-Open-Finance/api-specs) — the specs are the source of truth
- Do not hard-code environment-specific values (sandbox URLs, client IDs, credentials)
- Do not commit secrets, certificates, or personal keys
- Keep diffs focused on the actual change — do not reformat files wholesale

## Reporting issues

Open a GitHub issue with:
- Which skill or prompt the problem is in
- What is incorrect and what it should be
- Any context an agent would need to reproduce the behaviour

## Code of conduct

Be respectful and constructive. This is a community resource for the Open Finance ecosystem.
