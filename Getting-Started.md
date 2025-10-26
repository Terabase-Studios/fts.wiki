**FTS** (File Transfer System) is a lightweight CLI tool for file transfers. It also has a built-in application with:
* Lan chat
* Contacts & online users
* Easy-to-use transfers
* Transfer history

FTS is designed to be fast for local-network file transfer and communication.

---

## Installation

Install FTS globally using pip:

```bash
python -m pip install fts-tool
````
  
> \[!WARNING]
> Python must be installed and correctly added to your system PATH to run `fts` directly from the terminal.  

> \[!CAUTION]
> FTS should **NEVER** be run on a public network without permission from the **proper authorities**; there are safeguards in place to prevent FTS from running on public networks!

---

## Basic CLI usage:

Create a server to listen & receive files in `Downloads/fts` with a progress bar:

```bash
fts open Downloads/fts --progress
```

Send a file to that server (use --progress to show a progress bar):

```bash
fts send "C:\Users\You\Desktop\project.zip" 127.0.0.1 --progress
```

---

## Basic App usage

Run FTS without any arguments to start the built-in application:

```bash
fts
```

This opens the **FTS App Interface**, a local network hub for file transfers and communication. From here you can:

* Chat with other users on the local network
* Send and receive files through an easy visual interface
* View online users and manage contacts
* Review past transfers in the history panel

> \[!NOTE]
> A machine must have the App running to be discoverable by other users on the LAN.