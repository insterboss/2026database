# 2026database

Classroom tools workspace for Firebase-backed data experiments and Codex-assisted project work.

## Current Setup

- Firebase project: `pmaker-party-tools`
- Firestore rules file: `firestore.rules`
- Firebase CLI config: `firebase.json`
- Codex project guide: `AGENTS.md`
- Obsidian project note: `2026database/專案工作筆記.md`

## Firestore Rules

The current rules allow public reads from `wordcloud_words` and block writes. All other collections are denied by default.

## Working Mode

Use these Codex phrases:

- `啟動同步`: load project context and current status
- `收工同步`: summarize changes and update notes
- `專案工作模式初始化`: rebuild or verify the project working-mode setup
