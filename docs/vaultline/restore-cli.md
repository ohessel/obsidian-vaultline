# Restore and the command line

The sync engine also runs as a command line tool on Node.js 24 or later. You can use it to back up, check the stored data, or get your files back without Obsidian.

## Build and run

The command line tool is a separate build output from the plugin. `npm run build` writes `dist/coffer.js` next to the plugin files (`dist/main.js`, `dist/manifest.json`, `dist/styles.css`).

```sh
npm ci --ignore-scripts
npm run build
node dist/coffer.js --help
```

The file name still says "coffer" for now. If Node stops with `Cannot use import statement outside a module` after you copy the file elsewhere, rename it to `coffer.mjs`.

## Config file

By default the tool reads `coffer.json` in the current folder. Use `--config=<file>` for another one. For R2:

```json
{
  "vault": "/path/to/vault",
  "remote": {
    "type": "s3",
    "endpoint": "https://<account-id>.r2.cloudflarestorage.com",
    "region": "auto",
    "bucket": "my-vaults",
    "prefix": "notes"
  },
  "sync": { "deviceName": "backup-host" }
}
```

- `prefix` is the **Folder in bucket**. Use the same one as the app.
- `sync` holds optional settings. The defaults are 500 MB file size limit (`maxFileSizeMB`) and 30 days of history (`retentionDays`).
- Do not put secrets in this file.

## Secrets as environment variables

| Variable | Use |
| --- | --- |
| `COFFER_PASSPHRASE` | The vault passphrase |
| `COFFER_ACCESS_KEY` | S3 / R2 Access Key ID |
| `COFFER_SECRET_KEY` | S3 / R2 Secret Access Key |
| `COFFER_WEBDAV_PASSWORD` | WebDAV password |

These names still say "Coffer" for now.

Set them without printing them, for example from your password manager's command line tool, or type them at a prompt:

```sh
read -rs COFFER_PASSPHRASE && export COFFER_PASSPHRASE
read -rs COFFER_SECRET_KEY && export COFFER_SECRET_KEY
export COFFER_ACCESS_KEY=...
```

## Main commands

| Command | What it does |
| --- | --- |
| `export <dir>` | Writes a decrypted copy of the vault into a new or empty folder outside the vault. Changes nothing in storage. |
| `export <dir> --at=<time>` | The same, as the vault was at an earlier time. |
| `verify` | Checks the stored data end to end without changing it. |
| `verify --deep` | Also downloads and checks all current file data. Slower. |
| `status` | Says whether storage can be reached, the newest change, how each device keeps up, and conflict copies. Writes nothing. `--json` for scripts. Exits 1 when something is wrong. |

## Other commands

| Command | What it does |
| --- | --- |
| `sync` | Syncs the vault once. |
| `watch` | Syncs, then keeps syncing. `--poll=30` seconds between checks for changes, `--interval=300` seconds between full syncs. |
| `check` | Tests that the storage supports what sync needs. |
| `log` | Lists the times the vault can be restored to, each with a number. |
| `history <path>`, `restore <path> <seq>` | List versions of one file, and write one back into the vault. |
| `deleted [folder]` | Lists deleted files that can still be restored. |
| `restore-at <time> [folder] [--dry-run]` | Brings the vault or a folder back to an earlier time. |
| `activity`, `undo <number>` | List recent changes, and take one back out. |
| `repair [--deep]` | Stores again the data that `verify` found missing or damaged, from files in this vault. |
| `clean` | Deletes versions older than the retention window. |
| `change-passphrase` | Sets a new passphrase from `COFFER_NEW_PASSPHRASE`. |

Run `node dist/coffer.js --help` for the full list, including branches, shared folders and publishing.

## Restore without Obsidian

Use this if you lost every device, or want a plain copy of your files. You need the storage details, a key that can read the bucket, and the passphrase.

1. Build the tool (see above) on any computer with Node.js 24 or later.
2. Write `coffer.json` as shown above. `vault` can point to an empty folder; it is not used by `export`.
3. Set `COFFER_PASSPHRASE`, `COFFER_ACCESS_KEY` and `COFFER_SECRET_KEY`.
4. Check access:

   ```sh
   node dist/coffer.js status --config=coffer.json
   ```

5. Pick an empty folder outside the vault folder and export:

   ```sh
   node dist/coffer.js export ~/vault-restored --config=coffer.json
   ```

6. To get an earlier state, add `--at`. It takes a time such as `2026-11-10T14:30` (add `Z` for UTC), or a number from `log`:

   ```sh
   node dist/coffer.js log --config=coffer.json
   node dist/coffer.js export ~/vault-restored --at=2026-11-10T14:30Z --config=coffer.json
   ```

7. Open `~/vault-restored` as a vault in Obsidian, or read the files directly.

Notes:

- The target folder must be new or empty, or nothing is exported.
- File names, folder layout and modification times are restored. Empty folders are not stored, so they do not come back.
- You can export one folder only: `export <dir> <folder>`.
- If some files cannot be read, the command exits with 1 after writing the rest.

## Regular backups

Run `export` on a schedule into a new folder each time, and `verify` now and then. A copy made this way holds your notes unencrypted, so keep it somewhere you trust. For a routine backup, use the encrypted copy of the bucket described in [Backing up your vault bucket](backup.md) instead.
