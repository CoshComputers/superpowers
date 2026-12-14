# Installing Superpowers for OpenCode

## Prerequisites

- [OpenCode.ai](https://opencode.ai) installed

## Installation

OpenCode V2 requires version 2.0.4 or later. Review this guide and the plugin
files at the same full commit SHA before installation. For a local-only V2
installation, point OpenCode at the verified checkout directory containing
`index.js`. Keep that checkout at the reviewed commit. The Git-backed
configuration examples below fetch from GitHub.

### Local OpenCode V2 (2.0.4 or later)

Point `plugins` at the absolute path of the reviewed checkout directory
containing `index.js`:

```json
{
  "plugins": ["/absolute/path/to/reviewed/superpowers"]
}
```

OpenCode 2.0.4 and 2.0.7 reject a configured direct JavaScript-file path.
Discovered plugin symlinks remain supported.

### Git-backed OpenCode V1

Replace `REVIEWED_COMMIT_SHA` with the full SHA of the commit you reviewed.
The package manager fetches this revision from GitHub:

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#REVIEWED_COMMIT_SHA"]
}
```

### Git-backed OpenCode V2 (2.0.4 or later)

Use the same reviewed commit with the V2 configuration:

```json
{
  "plugins": ["superpowers@git+https://github.com/obra/superpowers.git#REVIEWED_COMMIT_SHA"]
}
```

Restart OpenCode. V2 uses the `opencode` command; `opencode2` may be available
as an alias. The plugin registers all skills.

Verify by asking: "Tell me about your superpowers"

OpenCode uses its own plugin install. If you also use Claude Code, Codex, or
another harness, install Superpowers separately for each one.

## Migrating from the old symlink-based install

If you previously installed superpowers using `git clone` and symlinks, remove the old setup:

```bash
# Remove old symlinks
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# Optionally remove the cloned repo
rm -rf ~/.config/opencode/superpowers

# Remove skills.paths from opencode.json if you added one for superpowers
```

Then follow the installation steps above.

## Usage

Use OpenCode's native `skill` tool:

```
use skill tool to list skills
use skill tool to load brainstorming
```

## Updating

For a local installation, point OpenCode at the checkout of the newly reviewed
commit. For a Git-backed installation, some OpenCode and Bun versions cache
the resolved dependency. If the plugin still loads the earlier commit after
you update the spec, clear OpenCode's package cache or reinstall the plugin.

To update a pinned install, review the new commit and replace the full SHA in
the spec (same form for the V1 `plugin` key and the V2 `plugins` key):

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#REVIEWED_COMMIT_SHA"]
}
```

On V2, pin `v6.4.1` or later; `v6.3.0` and earlier releases load only on V1.

## Troubleshooting

### Plugin not loading

1. Check logs. V1: `opencode run --print-logs "hello" 2>&1 | grep -i superpowers`.
   V2 loads plugins in the background server, so add `--standalone`:
   `opencode run --standalone --print-logs "hello" 2>&1 | grep -i superpowers`,
   or inspect `~/.local/share/opencode/log/opencode.log` filtering for `role=server`.
2. Verify the plugin line in your `opencode.json`
3. Make sure you're running a recent version of OpenCode

### Windows install issues

Some Windows OpenCode builds have upstream installer issues with git-backed
plugin specs, including cache paths for `git+https` URLs and Bun not finding
`git.exe` even when it works in a normal terminal. If OpenCode cannot install
the plugin, try installing with system npm and pointing OpenCode at the local
package:

```powershell
npm install superpowers@git+https://github.com/obra/superpowers.git#REVIEWED_COMMIT_SHA --prefix "$HOME\.config\opencode"
```

Then use the absolute path of the installed package in `opencode.json` for your
OpenCode version. OpenCode does not expand `~`; a `~/...` entry is treated as a
package name, not a local directory.

**V1:**

```json
{
  "plugin": ["C:\\Users\\<you>\\.config\\opencode\\node_modules\\superpowers"]
}
```

**V2 (2.0.4 or later):**

```json
{
  "plugins": ["C:\\Users\\<you>\\.config\\opencode\\node_modules\\superpowers"]
}
```

### Skills not found

1. Use `skill` tool to list what's discovered
2. Check that the plugin is loading (see above)

### Tool mapping

Skills speak in actions ("create a todo", "dispatch a subagent", "read a file"). The plugin injects a flavor-specific mapping — check your OpenCode version:

**V1 (`opencode` 1.x):**

- "Create a todo" / "mark complete in todo list" → `todowrite`
- `Subagent (general-purpose):` template → `task` tool with `subagent_type: "general"` (or `"explore"` for codebase exploration)
- "Invoke a skill" → OpenCode's native `skill` tool
- "Read a file" → `read`
- "Create a file" / "edit a file" / "delete a file" → `apply_patch` when available (OpenCode exposes it to most `gpt-` models); otherwise `write` to create or overwrite files, `edit` for targeted changes, and `bash` for deletion
- "Run a shell command" → `bash`
- "Search file contents" / "find files by name" → `grep`, `glob`
- "Fetch a URL" → `webfetch`

**V2 (`opencode` 2.0.4 or later; `opencode2` may be available as an alias):**

- "Create a todo" → `todowrite` when available (`experimental.todo`); otherwise track the plan in a markdown file instead
- `Subagent (general-purpose):` template → `subagent` tool with `agent: "general"` (or `"explore"`); pass `sessionID` to continue a previous subagent
- "Invoke a skill" → OpenCode's native `skill` tool
- "Read a file" → `read`
- "Create, edit, or delete files" → use `patch` with `patchText` when available; otherwise use `write` to create or overwrite files, `edit` for targeted changes, and `shell` for deletion
- "Run a shell command" → `shell` (`command`, `workdir`, `timeout`, `background`)
- "Search file contents" / "find files by name" → `grep`, `glob`
- "Fetch a URL" → `webfetch`
- "Search the web" → `websearch`

## Getting Help

- Report issues: https://github.com/obra/superpowers/issues
- Full documentation: https://github.com/obra/superpowers/blob/main/docs/README.opencode.md
