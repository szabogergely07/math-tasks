# OpenSpec workflow setup

Before using any OpenSpec skill, ensure the pinned CLI is available in the agent's shell. The skills invoke `openspec` directly; a one-shot `npx` command does not make it available to later commands.

From the repository root, run:

```bash
npm install --global --prefix "$HOME/.local" @fission-ai/openspec@2.2.0
export PATH="$HOME/.local/bin:$PATH"
openspec --version
openspec context --json
openspec list --json
```

Confirm the version is `2.2.0` and the context/list output identifies this repository's `openspec/` root before creating or applying a change. Keep the `PATH` export in effect for the shell running OpenSpec commands. In an ephemeral environment, repeat the setup at the start of the session. See the README's “OpenSpec für Änderungen” section.
