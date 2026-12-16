# Vaultline

A personal fork of [Coffer](https://github.com/chauduyphanvu/obsidian-coffer) by chauduyphanvu: end-to-end encrypted Obsidian sync to S3-compatible storage.

- **Base:** Coffer 0.13.0 (tag `0.13.0`, commit `c4065e5`).
- **License:** MIT. The original `LICENSE` and copyright notice are unchanged.
- **Branches:** `main` mirrors upstream. Fork work happens on `vaultline`.

## Goals

- Adapt Coffer to a personal setup: Cloudflare R2, macOS and iOS.
- Harden it further, and trim features this setup doesn't use.
- Offer generally useful changes back upstream as small pull requests.

## Following upstream

```sh
git fetch upstream --tags
git log --oneline vaultline..upstream/main
```

Upstream changes are merged deliberately, never automatically.
