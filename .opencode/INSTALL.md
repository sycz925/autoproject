# Installing Autoproject for OpenCode

## Prerequisites

- [OpenCode.ai](https://opencode.ai) installed

## Installation

Add autoproject to the `plugin` array in your `opencode.json` (global or project-level):

```json
{
  "plugin": ["autoproject@git+https://github.com/YOUR_USER/YOUR_REPO.git"]
}
```

Restart OpenCode. The plugin installs through OpenCode's plugin manager and registers the autoproject skill.

Verify by asking: "run /autoproject-init to start a new project"

OpenCode uses its own plugin install. If you also use Claude Code, Codex, or another harness, install Autoproject separately for each one.

## Usage

Use autoproject commands directly in chat:

```
/autoproject-init I want to build a task management app
```

Or invoke the skill through OpenCode's native `skill` tool:

```
use skill tool to load autoproject
```

## Updating

OpenCode installs Autoproject through a git-backed package spec. If updates don't appear after a restart, clear OpenCode's package cache or reinstall.

To pin a specific version:

```json
{
  "plugin": ["autoproject@git+https://github.com/YOUR_USER/YOUR_REPO.git#v1.0.0"]
}
```

## Troubleshooting

### Plugin not loading

1. Check logs: `opencode run --print-logs "hello" 2>&1 | grep -i autoproject`
2. Verify the plugin line in your `opencode.json`
3. Make sure you're running a recent version of OpenCode

### Windows install issues

Some Windows OpenCode builds have upstream installer issues with git-backed plugin specs. If OpenCode cannot install, try with system npm:

```powershell
npm install autoproject@git+https://github.com/YOUR_USER/YOUR_REPO.git --prefix "$HOME\.config\opencode"
```

Then use the installed package path in `opencode.json`:

```json
{
  "plugin": ["~/.config/opencode/node_modules/autoproject"]
}
```

### Skills not found

1. Use `skill` tool to list what's discovered
2. Check that the plugin is loading (see above)

## Getting Help

- Report issues: https://github.com/YOUR_USER/YOUR_REPO/issues