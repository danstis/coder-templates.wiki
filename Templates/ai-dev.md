# AI Development (ai-dev)

## Quick Links — homepage · docs · repo

- Claude Code — https://code.claude.com · https://code.claude.com/docs/en/overview · https://github.com/anthropics/claude-code
- OpenCode — https://opencode.ai · https://opencode.ai/docs · https://github.com/opencode-ai/opencode
- Relentless — https://arvorco.github.io/Relentless/ · README/docs in repo · https://github.com/ArvorCo/Relentless
- Codex (OpenAI Codex CLI) — repo/docs: https://github.com/openai/codex (see `docs/` in repo)
- GitHub Copilot (CLI) — https://github.com/features/copilot · CLI docs: https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line · gh extension: https://github.com/github/gh-copilot
- Gemini (Google) — product/docs: https://developers.generativeai.google/ · Vertex/Generative AI overview: https://cloud.google.com/vertex-ai/docs/generative-ai

## What this template provides

- Universal Docker-based Coder workspace with six pre-installed CLI coding agents (Claude Code, OpenCode, Relentless, Codex, Copilot + provider support for Gemini) and VS Code Web (`code-server`) on port `13337`.
- Selectable development stacks (Python uv/pip, Go) and optional AI plugins (`oh-my-claudecode`, `oh-my-opencode`).
- Persistent `/home/coder` Docker volume and real-time resource monitoring from the agent.
- Node 24 and GitHub CLI preinstalled by the base startup script.

## Authentication & quick usage notes

- All pre-installed CLI agents require authentication (API keys, provider logins or subscriptions). In headless/container environments prefer environment variables for auth.
- Common environment variables:

```bash
# example — paste into shell or workspace environment
export ANTHROPIC_API_KEY="sk-..."
export OPENAI_API_KEY="sk-..."
export GEMINI_API_KEY="your-google-key"
export GITHUB_TOKEN="ghp_..."
```

- Common interactive commands:
  - Claude Code: `claude login` or set `ANTHROPIC_API_KEY`
  - OpenCode: `opencode` (see `opencode.ai/docs`) or `opencode auth login`
  - Codex: run `codex` and follow sign-in (ChatGPT/Plus/Pro or API key as documented)
  - Copilot (terminal): install gh extension `gh extension install github/gh-copilot` and follow `gh` auth
  - Gemini: follow Google/Vertex AI auth (service account, API key, or gcloud auth depending on your setup)
- Notes: some tools have multiple auth paths (device auth, API key, hosted console). Check each tool's docs links above for the recommended/auth methods.

## Where to read and edit in this repository

- Template docs: `templates/ai-dev/README.md`  
- Terraform entrypoint: `templates/ai-dev/main.tf`  
- Startup & installers: `templates/ai-dev/scripts/` (see `common-deps.sh`, `base-ai-tools.sh`, `stacks/`, `agents/`)  
- Deployment helpers: `scripts/deploy-templates.sh` (Linux/macOS) and `.\scripts\deploy-templates.ps1` (Windows)  
- Use these files to update install steps, add stacks/plugins, or change agent choices.

## Quick deploy / test steps

1. Build/validate locally (in template dir):

```bash
cd templates/ai-dev
terraform init
terraform validate
```

2. Push the template to your Coder instance:

```bash
# requires coder CLI authenticated to your Coder instance
coder templates push ai-dev --directory templates/ai-dev
```

3. Create a workspace from the template in the Coder dashboard and set needed env vars (Anthropic/OpenAI/GCP/GitHub) in the workspace settings.

## Troubleshooting & tips

- If an agent fails to install non‑fatally, the startup script continues — check workspace logs to see errors from `base-ai-tools.sh` and installers in `templates/ai-dev/scripts/`.
- For headless installs prefer exporting API keys in the workspace environment rather than interactive logins.
- To enable Copilot features in OpenCode or other tools, ensure the workspace has a valid `GITHUB_TOKEN` with Copilot access and follow the tool-specific instructions.

## Suggested additions for the wiki page

- Keep the Quick Links block at the top (so users jump to docs/repos quickly).
- Link to `templates/ai-dev/README.md` for detailed deployment/auth steps.
- Add short examples for common auth flows (claude login, opencode init, gh auth login).
- Optionally add a minimal troubleshooting checklist (check logs, verify env vars, re-run installer scripts).

If you want, I can:
1) Paste this content into the GitHub wiki page for you, or  
2) Create a small PR that adds the same Quick Links block to `templates/ai-dev/README.md`.