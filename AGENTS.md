# 2026database AGENTS.md

## Project Context

Project name: 2026database
Workspace path: G:\我的雲端硬碟\2026database
GitHub repo: https://github.com/insterboss/2026database
Default branch: main
Firebase project: pmaker-party-tools

## Obsidian Sync

Obsidian vault: configured through the local Codex Obsidian MCP server
Project note: 2026database/專案工作筆記.md

Use the Obsidian note for durable session summaries, decisions, and next steps. Keep repo files as the source of truth for runnable configuration.

## Storage And Sync

- Workspace storage: Google Drive
- GitHub: https://github.com/insterboss/2026database
- Obsidian: 2026database/專案工作筆記.md
- Firebase: pmaker-party-tools

## Workflows

Startup:
- Use `startup-sync` when the user says 啟動同步 or asks to resume work.
- Read this file first.
- Check Git status and remotes.
- Read the Obsidian project note when available.
- Review Firebase files before changing database rules.
- Do not pull, commit, push, or deploy without explicit user approval.

Shutdown:
- Use `shutdown-sync` when the user says 收工同步 or asks to wrap up.
- Summarize changed files and verification.
- Update the Obsidian project note when available.
- Show Git status before any commit.
- Commit and push only when explicitly requested.

Initialization:
- Use `project-init-sync` when the user says 專案工作模式初始化 or asks to set up a classroom tools project.

## Safety Rules

- Do not commit `.env*`, API keys, tokens, Firebase Admin credentials, or local credential files.
- Do not commit `.codex/` or `.claude/`.
- Do not overwrite unrelated user changes.
- Prefer small, reviewable edits.
- Treat remote deploys as explicit actions requiring user approval.
