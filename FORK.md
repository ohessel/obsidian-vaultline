# Vaultline

A personal fork of [Coffer](https://github.com/chauduyphanvu/obsidian-coffer) by chauduyphanvu: end-to-end encrypted Obsidian sync to S3-compatible storage.

- **Base:** Coffer 0.13.0 (tag `0.13.0`, commit `c4065e5`).
- **License:** MIT. The original `LICENSE` and copyright notice are unchanged.
- **Branches:** `main` mirrors upstream. Fork work happens on `vaultline`.

## Goals

- Adapt Coffer to a personal setup: Cloudflare R2, macOS and iOS.
- Harden it further, and trim features this setup doesn't use.
- Offer generally useful changes back upstream as small pull requests.

## Documentation

User guides: [docs/vaultline](docs/vaultline/README.md): R2 setup, getting started on Mac and iPhone, restore with the command-line tool, FAQ.

## Following upstream

```sh
git fetch upstream --tags
git log --oneline vaultline..upstream/main
```

Upstream changes are merged deliberately, never automatically.

## How it works

![What Vaultline does](docs/vaultline/overview.svg)

Each device keeps the vault as plain text and encrypts it on the device, using a key unlocked by your passphrase, before anything is sent. The storage (here a Cloudflare R2 bucket) only ever holds encrypted objects with opaque names. The command-line tool can restore or export the vault from storage without Obsidian.

<details><summary>Mermaid version</summary>

```mermaid
flowchart LR
  subgraph Devices["Your devices (Obsidian)"]
    Mac["Mac: vault in plain text"]
    Phone["iPhone: vault in plain text"]
  end
  Enc["Encrypted on the device<br/>passphrase unlocks vault key<br/>AES-256-GCM<br/>names, folders, contents"]
  R2[("Cloudflare R2 bucket<br/>encrypted objects, opaque names")]
  CLI["Command-line tool<br/>restore or export without Obsidian"]
  Mac <-->|"sync every few seconds when active"| Enc
  Phone <-->|"sync every few seconds when active"| Enc
  Enc <--> R2
  R2 -->|"decrypts with your passphrase"| CLI
```

</details>

## Architecture

![Vaultline architecture](docs/vaultline/architecture.svg)

- **Clients:** the Obsidian plugin (`src/plugin`) and the Node command-line tool (`src/node/cli.ts`). Both use the same core.
- **Core (`src/core`):** no Obsidian imports. It holds the sync engine (plan, commit, pull), three-way merge, the repo (log, packs, snapshots, branches), crypto, the chunker and packer, retention and cleanup, and device heartbeats.
- **Crypto:** PBKDF2 unlocks a wrapped master key, HKDF derives sub-keys, AES-256-GCM seals objects, and an HMAC gives chunk ids.
- **Stores (`src/stores`):** a small `RemoteStore` interface (`get`, `put`, `list`, `delete`) with S3 (own SigV4 signing) and WebDAV implementations; the HTTP transport is injected (`fetch`, or `requestUrl` on mobile).
- **Coordination:** a commit is a conditional PUT (`If-None-Match: *`) of `log/<seq>`. The sequence number is the lock, so no server is needed.
- **Bucket layout:** `vault.json`, `log/`, `pack/`, `snap/`, `idx/`, `dev/` and `pruned`. Object contents are encrypted and names are opaque.

<details><summary>Mermaid version</summary>

```mermaid
flowchart TB
  subgraph Clients
    Plugin["Obsidian plugin (src/plugin)<br/>settings, setup, status, Time Machine UI<br/>requestUrl, SecretStorage"]
    CLI["Command-line tool (src/node/cli.ts)<br/>Node.js, keys from env vars"]
  end
  subgraph Core["Core (src/core, no Obsidian imports)"]
    Engine["Sync engine<br/>plan, commit, pull"]
    Merge["Merge<br/>three-way"]
    Repo["Repo<br/>log, packs, snapshots"]
    Crypto["Crypto<br/>PBKDF2, HKDF, AES-256-GCM, HMAC chunk ids"]
    Packer["Chunker and packer"]
    Retention["Retention and cleanup"]
    Devices["Devices heartbeat"]
  end
  subgraph Stores["Stores (src/stores)"]
    RS["RemoteStore<br/>get, put, list, delete"]
    S3["S3 store with own SigV4"]
    DAV["WebDAV store"]
  end
  subgraph Bucket["Remote bucket"]
    Objs["vault.json<br/>log/seq<br/>pack/id<br/>snap/seq<br/>idx/seq<br/>dev/id<br/>pruned"]
  end
  Plugin --> Engine
  CLI --> Engine
  Engine --> Merge
  Engine --> Repo
  Engine --> Retention
  Engine --> Devices
  Repo --> Crypto
  Repo --> Packer
  Repo --> RS
  RS --- S3
  RS --- DAV
  S3 -->|"conditional PUT log/seq with If-None-Match"| Objs
  DAV --> Objs
```

</details>
