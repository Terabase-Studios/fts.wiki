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
