The fts CLI allows opening a server to receive files and send files, along with a few utilities.

## Usage

```bash
fts COMMAND [OPTIONS] [--logfile FILE] [-q] [-v] 
```

Run `fts -h` to see all global options.
Each command has its own `-h/--help` flag.

## Commands

### `version`

Displays the FTS version

```bash
fts version
```

---

### `open`

Start a server and listen for incoming transfers.

```bash
fts open OUTPUT_PATH [OPTIONS]
```

**Arguments:**

* `OUTPUT_PATH` — Directory to save incoming transfers (required)

**Options:**

* `-d, --detached` — Run server in the background
* `-l, --limit` — Transfer rate limit (e.g. `500KB`, `2MB`, `1GB`)
* `-p, --port` — Override port used (0-65535)
* `-m, --max-concurrent-transfers` — Maximum transfers running at once (Ignored when --unprotected is active)
* `--ip` — Restrict requests to IP or hostname
* `--progress` — Show progress bar for incoming transfers
* `--unprotected` — Disable file request verification

---

### `send`

Connect to the target server and transfer the file

```bash
fts send PATH IP [OPTIONS]
```

**Arguments:**

* `PATH` — Path to the file being sent
* `IP` — Server IP to send to

**Options:**

* `-n, --name NAME` — Send file with this name
* `-p, --port PORT` — Override port used (change to port an open server is running on) (0-65535)
* `-l, --limit SIZE` — Max sending speed (e.g. 500KB, 2MB, 1GB)
* `--nocompress` — Skip compression (use if fts is compressing an already compressed file)
* `--progress` — Show progress bar for the transfer

> \[!NOTE]
> FTS automatically skips compression for files that are already compressed. Enable this option only if FTS still attempts to compress such files.

---

### `close`

Close a detached server

```bash
fts close
```

---

### `trust`

Allow a new certificate to be trusted if changed

```bash
fts trust IP
```

**Arguments:**

* `IP` — IP address whose certificate should be trusted

---

### `alias`

Manage aliases

```bash
fts alias ACTION [ARGS]
```

**Arguments:**

* `ACTION` — One of `add`, `remove`, `list`
* `NAME` — Alias name (required for `add/remove`)
* `VALUE` — Alias value (required for `add`)
* `TYPE` — One of `ip` or `dir` (required for `add`)

---