# Vaultline

Vaultline syncs an Obsidian vault between your devices through storage you control, such as Cloudflare R2. Everything is encrypted on your device before it is uploaded. Devices merge changes, and old versions stay restorable.

Vaultline is a fork of [Coffer](https://github.com/chauduyphanvu/obsidian-coffer) by chauduyphanvu, based on Coffer 0.13.0. It is MIT licensed, and the original license and copyright notice are kept. Credit for the sync engine goes to the upstream author. See [FORK.md](../../FORK.md) for the goals of the fork.

![Overview](overview.svg)

![Architecture](architecture.svg)

## Guides

| Guide | What it covers |
| --- | --- |
| [Set up Cloudflare R2](setup-r2.md) | Bucket, API token, Account ID, free tier, several vaults in one bucket |
| [Getting started](getting-started.md) | Install, first device, more devices, passphrase, first sync |
| [Restore and the command line](restore-cli.md) | The CLI, `export`, `verify`, `status`, restoring without Obsidian |
| [Backing up your vault bucket](backup.md) | A second encrypted copy with rclone, on a NAS or another S3 provider, and a restore drill |
| [FAQ](faq.md) | Costs, mobile limits, conflicts, history, what the storage provider sees |

## Name and status

- The plugin id is `vaultline`. Some texts in the app and some command names may still say "Coffer" for now. They are the same thing.
- There is no release yet. See [Getting started](getting-started.md) for how to install from a local build, and how to use BRAT once a release exists.

## Upstream documentation

The upstream documents in the parent folder (`docs/`) describe the full feature set: [Get started](../Get%20started.md), [Storage providers](../Storage%20providers.md), [Sync and conflicts](../Sync%20and%20conflicts.md), [History and restore](../History%20and%20restore.md), [Command line](../Command%20line.md) and [Security](../Security.md). They use the name Coffer.
