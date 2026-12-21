# claude-profiles

Several Claude Code accounts on one Mac, each signed in at the same time in its own terminal. Every
profile has its own login, settings, history, memory, plugins and MCP servers.

One zsh file over Claude Code's `CLAUDE_CONFIG_DIR`. No dependencies beyond `claude` itself.

## Install

```sh
git clone https://github.com/jorisrombouts/claude-profiles.git ~/tools/claude-profiles
echo 'source ~/tools/claude-profiles/claude-profiles.zsh' >> ~/.zshrc
source ~/.zshrc
```

Your existing `~/.claude` is the default profile. Add a second one and log in:

```
claude-profile add personal
claude-personal          # then /login with the other account
```

To give the default profile a name of your own, set it before the `source` line:

```sh
CLAUDE_PROFILES_DEFAULT=work
source ~/tools/claude-profiles/claude-profiles.zsh
```

## Usage

```
claude                          the default profile, as always
claude-<name>                   any other profile; accepts the usual claude arguments

claude-profile                  list profiles
claude-profile add <name>       create ~/.claude-<name> and the claude-<name> launcher
claude-profile remove <name>    delete a profile (asks first)
claude-profile status           login method and email per profile
```

Names use lowercase letters, digits, `-` and `_`.

## Editors and Claude Desktop

An app does not run the `claude-<name>` launchers; it uses the profile named by `CLAUDE_CONFIG_DIR` in
its own environment, and the default profile when that is unset.

**VS Code and Cursor.** To bind an editor to a profile, add both settings to its user `settings.json`.
The first covers the Claude Code chat panel, the second the integrated terminal. The extension accepts
only an absolute path.

```json
"claudeCode.environmentVariables": [
  { "name": "CLAUDE_CONFIG_DIR", "value": "/Users/you/.claude-personal" }
],
"terminal.integrated.env.osx": { "CLAUDE_CONFIG_DIR": "/Users/you/.claude-personal" }
```

An editor without these settings inherits `CLAUDE_CONFIG_DIR` from whatever started it: nothing when
opened from the Dock or Finder, the bound profile when opened with `code .` or `cursor .` from a bound
editor's terminal.

**Claude Desktop.** Desktop takes its environment from a login shell it starts with
`CLAUDE_DESKTOP_RESOLVING_ENVIRONMENT=1` set, so a line in `~/.zshrc` binds Desktop alone:

```sh
[[ -n $CLAUDE_DESKTOP_RESOLVING_ENVIRONMENT ]] && export CLAUDE_CONFIG_DIR="$HOME/.claude-personal"
```

Quit and reopen Desktop after the change. This sets the profile of Desktop's Claude Code sessions; the
Desktop app's own sign-in is separate. The variable is not in Anthropic's documentation and can change
with a Desktop release.

Each session records the app that started it as `"entrypoint"` (`claude-vscode` for both editors,
`claude-desktop`, `cli`) in `<profile>/sessions/*.json`, which shows which app writes to which profile.

## How it works

A profile is a directory: `~/.claude` for the default, `~/.claude-<name>` for the rest. Sourcing the file
defines one launcher per directory. `claude-<name>` runs `claude` with `CLAUDE_CONFIG_DIR` pointing at
that directory; the default profile's launcher runs it with the variable unset.

Claude Code stores everything under that directory and keeps the login in a Keychain item tied to it
(`Claude Code-credentials` for the default, `Claude Code-credentials-<hash>` for any other), so a `/login`
in one profile leaves the others signed in.

The file also appends `~/.local/bin`, where Claude Code's native installer puts `claude`, to `PATH` when
it is missing.

## What is and is not isolated

| Per profile | Shared |
|---|---|
| login and organisation | the `claude` binary and its version |
| `settings.json`, memory, history | a repo's own `CLAUDE.md` and `.claude/` |
| plugins, marketplaces, org-synced plugins | Chrome integration |
| MCP servers, projects, sessions | git identity (`~/.gitconfig`) |
| | `gh` login (`~/.config/gh`) |
| | AWS credentials (`~/.aws`) |

Chrome has one native-host registration for Claude Code, and it runs `claude` without
`CLAUDE_CONFIG_DIR`, so the browser belongs to the default profile. `claude-profile add` writes
`"claudeInChromeDefaultEnabled": false` into each new profile so it stays that way.

git, `gh` and AWS read their own files, so every profile commits, pushes and calls AWS as the same
identity. Scope them yourself: an `includeIf "gitdir:~/Projects/Personal/"` in `~/.gitconfig` for a
per-folder email, and in a profile's `settings.json` an `env` entry such as `"GH_CONFIG_DIR": "/var/empty"`
or `"AWS_CONFIG_FILE": "/dev/null"` with a `Read(~/.aws/**)` deny to keep that profile out.

## Uninstall

Remove the `source` line from `~/.zshrc`. Profile directories are left in place; delete the ones you
no longer want.

## Development

```
zsh test.zsh
```

Runs against a temporary `HOME` with a stub `claude`; prints `ok` or the first failing check.
