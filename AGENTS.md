<!-- BEGIN:digg-org-rules -->
<!-- Copied from digg-consulting/ORG-RULES.md by sync-org-rules.sh. Edit the master, not this block. -->

## Org rules (digg-consulting)

These rules apply to every repository in github.com/digg-consulting. This repo's own rules follow in the next section; where they conflict, the repo's rules win.

- **Git identity:** commit as David Gadoury <gadouryd@gmail.com>. Commit messages list only the human author: no `Co-authored-by` or other trailers for Claude, Cursor, Kilo or any AI tool.
- **Remotes:** `origin` is `git@github.com:digg-consulting/<repo>.git`; the default branch is `main`.
- **Pushing:** pushing through Claude's GitHub integration is fine. Never force-push, rewrite pushed history or delete remote branches without asking first.
- **Before every commit:** run `git status` and read what is staged. Never commit secrets (`.env`, API keys, tokens, private keys) or customer data (call transcripts, participant lists, client billing data).
- **Tests:** run the repo's tests before committing code changes; the commands are in the repo section below.
- **Handoffs:** handoff notes go in `docs/handoffs/handoff-<topic>-<YYYY-MM-DD>.md` and are committed.
- **Agent config:** project rules live in `AGENTS.md` (this file); `CLAUDE.md` only imports it. Don't add rules to `.cursor/`, `.kilo/rules/` or `.kilocode/rules/`. Commit `.claude/settings.json`; keep `.claude/settings.local.json` and `CLAUDE.local.md` gitignored.
- **Config and cache paths:** tools follow XDG under the `digg/<tool>` namespace: `~/.config/digg/<tool>/`, `~/.cache/digg/<tool>/`.

<!-- END:digg-org-rules -->

## This repo: cursor-ollama-gateway

A macOS gateway that puts Caddy (bearer-token auth, path rules) in front of a local Ollama, with an optional public HTTPS tunnel (ngrok or similar).

- **Scripts:** `scripts/` (`start-stack.sh`, `stop-stack.sh`, `status-stack.sh`, `generate-secrets.sh`, installers); launchd agents in `launchd/`.
- **Check config:** `caddy validate --config "${XDG_CONFIG_HOME:-$HOME/.config}/cursor-ollama-gateway/Caddyfile"`
- **Docs:** `docs/` (`COMPONENTS.md`, `SECURITY.md`, `TROUBLESHOOTING.md`).
- Secrets come from `.env` (never committed; `.env.example` has placeholders only). Never commit tokens, ngrok auth or anything in `logs/`.
