# Swindon Hunters Digital Platform: Copilot Agent Package

This package configures a **Microsoft 365 Copilot planning agent** and a **GitHub Copilot implementation workspace**. No agent has been deployed automatically.

## Quick start
1. Create a private GitHub repository named `swindon-Hunters-platform` in a personal account, not your employer's organisation.
2. Copy the `docs/`, `.github/`, and `skills/` directories into it. Keep secrets and real member/payment records out of Git.
3. In Microsoft 365 Copilot's agent builder, use `agent/name-and-description.md` and `agent/instructions.md`.
4. Add the documents in `docs/` as knowledge. Uploading is a snapshot, not a live GitHub sync. Refresh after major changes, or configure a supported connector if available.
5. Use `agent/conversation-starters.md` to test the agent. Use GitHub Copilot in VS Code for implementation.
6. Review the decision register before approving any architecture or cloud spending.

## Caution
The project is personal. If using a work-managed Microsoft 365 tenant, confirm employer policies before uploading personal project material. Never include club member personal data, financial statements, secrets, API keys or credentials in agent knowledge.

The `skills/` directories are reusable SKILL.md templates for supported skill-capable environments. The Microsoft 365 agent builder may not accept skill folders directly; in that case use their content as instructions or knowledge. The repository's `.github/copilot-instructions.md` is intended for GitHub Copilot.
