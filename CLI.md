# FTS CLI

The FTS CLI allows you to **open a server**, **send files**, and access a few utilities.

## Usage

```bash
fts COMMAND [OPTIONS] [--logfile FILE] [-q] [-v]
```

Run `fts -h` to see all global options.
Each command also supports its own `-h/--help` flag.

---

## Commands

### `open`

Start a server and listen for incoming transfers.

```bash
fts open OUTPUT_PATH [OPTIONS]
```

**Arguments:**

* `OUTPUT_PATH` — Directory to save incoming transfers (required)

**Options:**

* `-d, --detached` — Run server in the background
* `-l, --limit SIZE` — Transfer rate limit (e.g., `500KB`, `2MB`, `1GB`)
* `-p, --port PORT` — Override the port used (0–65535)
* `-m, --max-concurrent-transfers N` — Maximum concurrent transfers (ignored if `--unprotected` is active)
* `--ip IP` — Restrict requests to a specific IP or hostname
* `--progress` — Show progress bar for incoming transfers
* `--unprotected` — Disable file request verification

---

### `send`

Connect to a target server and transfer a file.

```bash
fts send PATH IP [OPTIONS]
```

**Arguments:**

* `PATH` — Path to the file being sent
* `IP` — Server IP to send to

**Options:**

* `-n, --name NAME` — Send the file under this name
* `-p, --port PORT` — Override the server port (0–65535)
* `-l, --limit SIZE` — Max sending speed (e.g., `500KB`, `2MB`, `1GB`)
* `--nocompress` — Skip compression (use for already compressed files)
* `--progress` — Show progress bar for the transfer

> [!NOTE]
> FTS automatically skips compression for files that are already compressed. Use `--nocompress` only if FTS still attempts to compress such files.

---

### `close`

Close a detached server.

```bash
fts close
```

---

### `trust`

Allow a new certificate to be trusted if it has changed.

```bash
fts trust IP
```

**Arguments:**

* `IP` — IP address whose certificate should be trusted

---

### `alias`

Manage aliases for servers or directories.

```bash
fts alias ACTION [ARGS]
```

**Arguments:**

* `ACTION` — One of `add`, `remove`, `list`
* `NAME` — Alias name (required for `add`/`remove`)
* `VALUE` — Alias value (required for `add`)
* `TYPE` — One of `ip` or `dir` (required for `add`)

---

### `cache`

Manage the FTS cache and related application data.

```bash
fts cache SUBCOMMAND [OPTIONS]
```

**Subcommands:**

* `show` — Display the cache as a tree with file size and purpose
* `backup` — Save a copy of the current cache
* `restore` — Restore the cache from the last backup
* `clean` — Perform cache cleanup at various levels

---

#### `cache show`

Display the contents of the cache directory as an ASCII tree.
Shows each file’s size and purpose for quick inspection.

```bash
fts cache show [OPTIONS]
```

**Options:**

* `-y, --yes` — Skip confirmation prompts and warnings

---

#### `cache backup`

Create a ZIP backup of the current cache inside `~/.fts/backup.zip`.

```bash
fts cache backup [OPTIONS]
```

**Options:**

* `-y, --yes` — Skip confirmation prompts and overwrite existing backups

---

#### `cache restore`

Restore the cache from the most recent backup.
Copies the backup into a temporary folder, purges the existing cache,
and unpacks the backup to the application directory.

```bash
fts cache restore [OPTIONS]
```

**Options:**

* `-y, --yes` — Skip confirmation prompts and warnings

---

#### `cache clean`

Perform staged cache cleanup at various levels of severity.

```bash
fts cache clean [OPTIONS]
```

**Options:**

* `-y, --yes` — Skip confirmation prompts and warnings
* `-l, --level LEVEL` — Specify cleanup depth (default: `clean`)

**Levels:**

* `clean` — Remove chats, seen IPs, and transfer logs
* `clear` — Includes `clean` + removes debug logs, contacts, and muted users
* `reset` — Includes `clear` + removes configuration files, aliases, and fingerprints
* `purge` — Delete the entire `~/.fts` directory (all data, configs, cache)

> [!CAUTION]
> `purge` permanently removes all cache and backup data.   
> Use only if you intend to completely remove fts before uninstalling with pip.

---

### `plugins`

Manage TUI plugins for FTS. Plugins can extend or modify functionality and are signed to prevent malicious use.

```bash
fts plugins SUBCOMMAND [OPTIONS]
```

**Subcommands:**

* `show` — Show all or a specific installed plugin
* `install` — Install or update plugins
* `upgrade` — Update all installed plugins
* `uninstall` — Remove plugins

---

#### `plugins show`

Show all installable plugins or detailed info about a specific, already installed plugin.

```bash
fts plugins show [OPTIONS]
```

**Options:**

* `-p, --plugin PLUGIN` — Show detailed information for a specific installed plugin

---

#### `plugins install`

Install one or more plugins, or update existing ones.

```bash
fts plugins install PLUGIN [PLUGIN ...]
```

**Arguments:**

* `PLUGIN` — Name(s) of plugin(s) to install. Use `all` to install all available plugins.

---

#### `plugins upgrade`

Update all installed plugins to their latest versions.

```bash
fts plugins upgrade [OPTIONS]
```

**Options:**

* `-f, --force` — Reinstall all installed plugins, even if up to date

>[!WARNING] 
> Both upgrade and install update the plugin hashes. This makes any outdated plugins no longer compatible!
---

#### `plugins uninstall`

Remove one or more installed plugins.

```bash
fts plugins uninstall PLUGIN [PLUGIN ...] [OPTIONS]
```

**Arguments:**

* `PLUGIN` — Name(s) of plugin(s) to uninstall. Use `all` to uninstall all installed plugins.

**Options:**

* `-a, --all` — Remove plugin-generated files from cache.