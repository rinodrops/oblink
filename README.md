# oblink

A shell script to manage shared Obsidian settings across multiple vaults via symlinks.

## What is oblink?

`oblink` helps you share Obsidian configuration files (themes, plugins, hotkeys, etc.) across multiple vaults by maintaining a central store. Instead of manually copying settings between vaults, `oblink` uses symlinks to keep everything in sync automatically.

## Installation

1. Clone or download this repository
2. Add the script to your PATH:
   ```bash
   ln -s /path/to/oblink/oblink /usr/local/bin/oblink
   ```
3. Verify installation:
   ```bash
   oblink version
   ```

## Quick Start

### First Vault (Primary Setup)

1. Navigate to your vault root directory (the folder containing `.obsidian/`)
2. Push your settings to the shared store:
   ```bash
   cd /path/to/your/first/vault
   oblink push
   ```

This moves your settings to `~/.config/obsidian/` (or `$XDG_CONFIG_HOME/obsidian/`) and replaces them with symlinks.

### Additional Vaults

On the same machine or a different machine with the same store location:

```bash
cd /path/to/your/second/vault
oblink link
```

This creates symlinks to the shared store. Your settings are now synchronized!

### iCloud Drive or Network Storage

If your vault is on iCloud Drive or another service that doesn't support symlinks, use `copy` instead:

```bash
cd /path/to/your/icloud/vault
oblink copy
```

This creates real copies instead of symlinks. Re-run `oblink copy --force` to update when settings change.

## Usage

```
oblink <subcommand> [options]
```

### Subcommands

- `push` — Move vault config to store and replace with symlinks (use on your first vault)
- `link` — Link vault config to existing store entries (use on additional vaults)
- `unlink` — Replace symlinks with real copies; store is preserved (reverse of `link`)
- `copy` — Copy store entries into vault as real files, no symlinks (for iCloud, etc.)
- `help` — Show help message
- `version` — Show version number

### Options

- `-f`, `-y`, `--force` — Answer yes to all conflict prompts
  - **WARNING**: `push --force` may overwrite settings from another vault
- `-v`, `--verbose` — Print detailed messages for all operations (default: errors only)

## What Gets Synced?

`oblink` manages these files and directories:

- `app.json` — App settings
- `appearance.json` — Theme and appearance settings
- `core-plugins.json` — Core plugins configuration
- `community-plugins.json` — Community plugins list
- `hotkeys.json` — Keyboard shortcuts
- `plugins/` — All plugin data and settings
- `themes/` — Custom themes
- `snippets/` — CSS snippets

**Note**: Workspace files (`workspace.json`, `workspace-mobile.json`, `bookmarks.json`) are intentionally excluded to keep vault-specific state separate.

## Store Location

Settings are stored at:
```
${XDG_CONFIG_HOME:-$HOME/.config}/obsidian/
```

If `$XDG_CONFIG_HOME` is set, it's used; otherwise defaults to `~/.config/obsidian/`.

## Requirements

- Bash 3.2+ (macOS default shell is compatible)
- macOS or Linux
- Standard UNIX tools: `cp`, `rm`, `ln`, `readlink`

## Examples

### Sync settings across two vaults on the same machine

```bash
# First vault
cd ~/Documents/Vault1
oblink push

# Second vault
cd ~/Documents/Vault2
oblink link
```

### Stop using symlinks (turn back into regular files)

```bash
cd ~/Documents/MyVault
oblink unlink
```

### Update iCloud vault with latest settings

```bash
cd ~/Library/Mobile\ Documents/iCloud~md~obsidian/Documents/MyVault
oblink copy --force
```

## Troubleshooting

**Error: "Store directory does not exist"**
- Run `oblink push` from a configured vault first to create the store

**Error: "symlink pointing to [elsewhere]"**
- Manual intervention required. The target is linked to an unexpected location
- Remove or move the conflicting symlink, then try again

**Want to see what's happening?**
- Use `--verbose` flag: `oblink link --verbose`

## License

MIT License - see [LICENSE](LICENSE) file for details.
