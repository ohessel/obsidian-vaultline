# Backing up your vault bucket

The sync bucket is not a backup. This guide sets up a second, encrypted copy of it that you can restore from. It takes about an hour, plus one restore test.

## Why the bucket is not a backup

Every device syncs with the same bucket. Anything that damages the bucket reaches all devices:

- The bucket is deleted by mistake, or the account is closed.
- A write token leaks, and someone deletes or overwrites objects.
- The sync history is damaged by a bug, or by a device that misbehaves.

Vaultline keeps old versions of your notes, but those versions live in the same bucket. If the bucket is gone, so is the history.

You have three ways to make a copy:

| Way | Good for | Problem |
| --- | --- | --- |
| `export` from the CLI | A plain copy of your notes | It writes **unencrypted** files. Fine into an encrypted disk image. Not for a routine job. |
| A device backup, such as Time Machine | The plaintext notes on that device | It covers one device, not the bucket. It does not hold the sync history. |
| **A raw copy of the encrypted bucket** | A full restore, with history | You need to set it up once |

The raw copy is the recommended backup:

- It stays encrypted. The backup target never sees your notes.
- You do not need the passphrase to make it.
- It includes `vault.json`, which holds your vault key wrapped with your passphrase.

A device backup is a good complement. It is not a replacement.

Keep your passphrase in a password manager. A backup of the bucket is useless without it.

## Design

One scheduled job runs [rclone](https://rclone.org). It reads from the bucket and writes to the backup target.

```text
sync bucket (R2)  --read-only token-->  rclone job  -->  NAS or second S3 bucket
```

Three rules:

1. **A separate read-only token.** The job uses its own R2 token with the **Object Read only** permission. It cannot change the sync bucket.
2. **The target's credentials stay on the machine that runs the job.** They are never in Obsidian and never on your devices. A leaked sync token then cannot delete your backups.
3. **Keep old versions.** Details below.

### Pick a target

| Target | Notes |
| --- | --- |
| **A NAS over SMB** | The most common choice. Any NAS that offers an SMB share works. |
| **An S3 provider other than the one that hosts the sync bucket** | A different company, so one account problem cannot hit both copies. |

Use one of these, or both.

### Keep old versions

The job uses `rclone sync`, so that `current/` mirrors the bucket exactly. A restore needs an exact image of the bucket. `rclone copy` would never remove objects that Vaultline later deletes, and the restored vault would contain data that does not belong there.

Plain `sync` also removes things. So use `--backup-dir` to move every object that the bucket deletes or overwrites into a dated folder, instead of destroying it:

```text
backups/vaultline/
  current/            exact mirror of the bucket
  archive/
    2026-12-07/       objects removed or replaced in the run of that day
    2026-12-14/
```

`current/` is a mirror, and `archive/` is the extra history. Vaultline rarely deletes or rewrites objects, so most dated folders stay small; they grow when old history is cleaned up. Delete old dated folders when you no longer need them.

In addition to that, keep snapshots on the target:

- **NAS:** turn on snapshots for the backup share. On a Synology with Btrfs, use Snapshot Replication. Other NAS systems have a similar feature.
- **S3 target:** turn on bucket versioning, or object lock if the provider has it.

Two limits of `--backup-dir`, from the rclone documentation: it must be on the same remote as the destination, and it must not overlap the destination folder. The layout above follows both.

## Create the read-only R2 token

This is like [step 3 of the R2 guide](setup-r2.md#3-create-an-api-token-for-each-device), with one change:

1. Open **R2 Object Storage**, then **Manage API tokens**, then **Create API token**.
2. Name it `vaultline-backup`.
3. Set the permission to **Object Read only**.
4. Under bucket scope, choose **Apply to specific buckets only** and select your bucket.
5. Create the token and copy the **Access Key ID** and the **Secret Access Key** into your password manager.

Your Account ID is explained in [step 4 of the same guide](setup-r2.md#4-find-your-account-id).

## Configure rclone

Install rclone on the machine that runs the job. Run `rclone config file` to see where `rclone.conf` lives. You can edit the file by hand. Use placeholders as below, and fill them in yourself.

The option names come from the rclone documentation for the [S3](https://rclone.org/s3/) and [SMB](https://rclone.org/smb/) backends.

### Source: the sync bucket

```ini
[r2]
type = s3
provider = Cloudflare
access_key_id = <READ_ONLY_ACCESS_KEY_ID>
secret_access_key = <READ_ONLY_SECRET_ACCESS_KEY>
region = auto
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com
acl = private
no_check_bucket = true
```

`no_check_bucket = true` stops rclone from trying to create or check the bucket, which the read-only token cannot do.

### Target A: a NAS over SMB

```ini
[nas]
type = smb
host = <NAS_HOST_NAME_OR_IP>
user = <NAS_USER>
pass = <OBSCURED_PASSWORD>
```

`pass` must be obscured. Do not paste the plain password. Either run `rclone config` and let it ask for the password, or run:

```sh
rclone obscure 'the-password'
```

and paste the output. Obscured is not encrypted, so protect `rclone.conf` like a password file (`chmod 600`).

Optional keys are `port` (default 445) and `domain` (default `WORKGROUP`).

The first part of the path is the share name. `nas:backups/vaultline` means the share `backups` and the folder `vaultline` in it. Run `rclone lsd nas:` to see the shares. Create a NAS user that can write to this share only.

### Target B: another S3 provider

```ini
[offsite]
type = s3
provider = Other
access_key_id = <TARGET_ACCESS_KEY_ID>
secret_access_key = <TARGET_SECRET_ACCESS_KEY>
endpoint = <TARGET_S3_ENDPOINT>
region = <TARGET_REGION>
no_check_bucket = true
```

Create the target bucket first, in the provider's console. Use a key that is valid for that bucket only. If your provider has its own entry in the `provider` list of the rclone documentation, use it instead of `Other`.

## The job

This script mirrors the bucket to the NAS and moves removed or replaced objects into a dated folder. Save it as `~/bin/vaultline-backup.sh` and make it executable.

```sh
#!/usr/bin/env bash
set -euo pipefail

SOURCE="r2:<BUCKET_NAME>"          # add /<FOLDER> if your vault uses a folder in the bucket
TARGET="nas:backups/vaultline"     # or offsite:<TARGET_BUCKET>/vaultline
LOG="$HOME/Library/Logs/vaultline-backup.log"   # on Linux, use e.g. $HOME/vaultline-backup.log
DAY="$(date +%Y-%m-%d)"

echo "=== $(date -u +%FT%TZ) start" >> "$LOG"

rclone sync "$SOURCE" "$TARGET/current" \
  --backup-dir "$TARGET/archive/$DAY" \
  --log-file "$LOG" --log-level INFO \
  --retries 3

echo "=== $(date -u +%FT%TZ) done" >> "$LOG"
```

Notes:

- With `set -e`, the script stops on the first error and exits with a non-zero code. rclone exits with 0 only when the run was complete.
- A vault that lives in a folder: use `r2:<BUCKET_NAME>/<FOLDER>` as the source. If the bucket holds several vaults, you can instead back up the whole bucket, so that all of them are covered. The restore drill below then uses the folder as `prefix`.
- Run it by hand with `--dry-run` added once, and read the log, before you schedule it.
- Run it when your devices are idle, for example at night. That avoids copying a bucket in the middle of a sync. If a run does catch one, the next run fixes it, and `verify` in the restore drill shows whether the copy is complete.
- The first run copies everything. Later runs copy only what changed.
- Do not add `--delete-excluded` or filters.

### Schedule on macOS

Save this as `~/Library/LaunchAgents/com.example.vaultline-backup.plist`. It runs every Sunday at 03:00. Replace `<USER>` with your user name.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.example.vaultline-backup</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string>
    <string>/Users/<USER>/bin/vaultline-backup.sh</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
  <key>StartCalendarInterval</key>
  <dict>
    <key>Weekday</key>
    <integer>0</integer>
    <key>Hour</key>
    <integer>3</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>
</dict>
</plist>
```

Load it:

```sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.vaultline-backup.plist
```

Test it right away with `launchctl kickstart gui/$(id -u)/com.example.vaultline-backup`. If the Mac sleeps at the set time, launchd runs the job when it wakes up. If `rclone` is installed somewhere else, add its folder to `PATH` above.

For a daily job, remove the `Weekday` key.

### Run it on the NAS itself

If the NAS can run containers, you can run the job there, next to the data, and no computer needs to stay on. Use the `rclone/rclone` Docker image. Put `rclone.conf` in a folder, and let the NAS task scheduler run the same `rclone sync` command with a local path as the target, for example:

```sh
docker run --rm \
  -v /volume1/docker/rclone:/config/rclone \
  -v /volume1/backups/vaultline:/data \
  rclone/rclone sync r2:<BUCKET_NAME> /data/current \
  --backup-dir /data/archive/$(date +%Y-%m-%d)
```

The paths depend on your NAS. Here the NAS stores the files directly, so you do not need the `nas` remote. When the target is a local path, give `--backup-dir` as an absolute path too. Without containers, run the script from a Mac or Linux machine, as above.

### Know when it fails

Keep it simple:

- Check the exit code. On a failure, send yourself a message, for example with a monitoring service such as Healthchecks that you ping only after a successful run.
- Or look at the age of the log file now and then. `ls -l` on the log shows the last run. If it is older than your schedule, the job did not run.

A backup that has silently stopped is the usual way backups fail.

## Restore drill

Do this once after setup, and again every few months. A backup you have never restored is a guess.

You need the passphrase and the built CLI (see [Restore and the command line](restore-cli.md)).

### From a NAS

The CLI can read a plain folder as storage. A mounted SMB share is such a folder, so you need no extra tools.

1. Mount the share. On a Mac: in the Finder, choose **Go**, then **Connect to Server**, and enter `smb://<NAS_HOST_NAME_OR_IP>/backups`. The share appears as `/Volumes/backups`.

2. Make an empty working folder and write a throwaway `coffer.json`:

   ```sh
   mkdir -p ~/restore-drill/work
   ```

   ```json
   {
     "vault": "/Users/<USER>/restore-drill/work",
     "remote": { "type": "folder", "path": "/Volumes/backups/vaultline/current/<FOLDER>" },
     "sync": { "readOnly": true }
   }
   ```

   - `path` is the mirror on the NAS. Add the **Folder in bucket** you use in the app, or leave `/<FOLDER>` out if your vault is at the top of the bucket.
   - `"readOnly": true` makes this config only read.
   - If the share is not mounted, `status`, `verify` and `export` stop with an error that says the storage folder is missing, and they create nothing. A quick check first: `ls /Volumes/backups/vaultline/current/<FOLDER>` must list `vault.json`.

3. Enter the passphrase without it showing on screen:

   ```sh
   read -rs COFFER_PASSPHRASE && export COFFER_PASSPHRASE
   ```

4. Check the backup, then export it into an empty folder:

   ```sh
   node dist/coffer.js status --config=coffer.json
   node dist/coffer.js verify --config=coffer.json
   node dist/coffer.js export ~/restore-drill/vault --config=coffer.json
   ```

   Use `verify --deep` now and then. It reads all file data, so it is slower.

5. Compare the result with your vault. For the notes that did not change since the backup, nothing should differ:

   ```sh
   diff -rq ~/restore-drill/vault /path/to/your/vault --exclude=.obsidian --exclude=.coffer
   ```

   Files you changed after the last backup run will show up. That is expected. Missing files are not.

6. Delete `~/restore-drill`, because the exported copy is **not encrypted**. Then eject the share.

To restore an earlier state from the backup, use `export --at=<time>`, as in [Restore and the command line](restore-cli.md#restore-without-obsidian).

The `export` command writes into a new folder. It does not change the backup.

### From a local copy

The same works with any folder that holds a copy of the bucket, for example on an external drive, or after `rclone copy nas:backups/vaultline/current ~/bucket-copy` on a machine that cannot mount the share. Point `path` at that folder, plus the vault's folder if it has one, and run the same commands.

### From an S3 target

Point the CLI config directly at the backup bucket. Use a **read-only** key of the target, and `readOnly` in the config:

```json
{
  "vault": "/Users/<USER>/restore-drill/work",
  "remote": {
    "type": "s3",
    "endpoint": "https://<TARGET_S3_ENDPOINT>",
    "region": "<TARGET_REGION>",
    "bucket": "<TARGET_BUCKET>",
    "prefix": "vaultline/current/<FOLDER>"
  },
  "sync": { "readOnly": true }
}
```

Here `prefix` is the path inside the backup bucket: the `vaultline/current` of the job, then the vault's own folder if it has one. Set `COFFER_PASSPHRASE` as above, set `COFFER_ACCESS_KEY` and `COFFER_SECRET_KEY` to the read-only key of the target, and run `status`, `verify` and `export` as above. If the provider needs virtual-host addressing instead of path-style, add `"pathStyle": false`.

### If you must restore into a live bucket

Real disaster: the bucket is gone. Create a new bucket, copy `current/` back into it with rclone (using a write key that you create for this), and point the devices at it. A device that has synced before may stop and say the history in storage is not the one it saw. The CLI has `accept-storage` for the case "storage was put back to a backup on purpose". Read its help (`node dist/coffer.js --help`) before you use it. Do this with your devices open one at a time, not all at once.

## Checklist

- [ ] The sync bucket has no lifecycle rules (see [Set up Cloudflare R2](setup-r2.md)).
- [ ] A read-only R2 token for the bucket exists, used only by the backup job.
- [ ] The target credentials are only on the machine that runs the job.
- [ ] The job copies with `rclone sync` and `--backup-dir` into a dated folder, and `current/` mirrors the bucket.
- [ ] The target keeps snapshots, versioning or object lock.
- [ ] The job runs on a schedule, when devices are idle.
- [ ] You notice when the job fails (exit code or log age).
- [ ] You did a restore drill with `verify` and `export`, and compared the result.
- [ ] The passphrase is in a password manager, separate from the backup.
- [ ] A device backup such as Time Machine covers your devices as well.
- [ ] You repeat the restore drill every few months.
