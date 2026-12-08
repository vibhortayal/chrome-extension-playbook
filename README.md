# chrome-extension-playbook

A Claude skill with an engineering playbook for Chrome extensions (Manifest V3): project setup, tests, logging, debugging, stored-data migrations, lint and types, CI, releases and docs. It also has a starter list for new extensions and a check list to run before each pull request.

## Pairs with Google's chrome-extensions skill

This skill does not repeat API rules or Chrome Web Store rules. For those, it tells Claude to load Google's `chrome-extensions` skill from [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance). Install both.

## Install as a Claude skill

- **Claude.ai or Claude desktop:** zip this folder (with `SKILL.md` at the top), then upload it where you manage skills in Settings.
- **Claude Code:** copy this folder to `~/.claude/skills/chrome-extension-playbook/` (all projects) or `.claude/skills/chrome-extension-playbook/` in one repo.

## Files

- `SKILL.md`: the skill itself (frontmatter plus instructions).
