# FAQ

## Costs

**What does it cost on R2?**
For a notes vault, nothing in practice. See the free tier in [Set up Cloudflare R2](setup-r2.md).

**Does idle polling cost money?**
Very little. Devices look at storage now and then to see whether another device synced. In our measurement, an idle device used roughly a few dozen read operations per hour. That is far below the free tier of 10 million reads a month.

**How many requests does a large vault need?**
Small notes are packed together. In our test, 20,000 notes were sent in 9 write requests. Large files are split into chunks of roughly 300 KB, so a 100 MB file needs a few hundred writes.

## Mobile

**Does it sync in the background on iPhone?**
No. The app must be open to sync. On mobile, Vaultline sends changes before the system stops the app, but it cannot run while the app is closed. Open Obsidian to catch up.

**Is there a file size limit?**
Yes. The default is 500 MB on desktop and 200 MB on mobile. Larger files stay on their device and are listed as problems. Very large files use a lot of memory while they sync, roughly the file size or a bit more, so a phone may struggle with files near the limit.

**What if a large upload is interrupted?**
Sync starts again and completes. A large file starts over from the beginning.

**Where do I create the vault on iPhone?**
Choose **On My iPhone**, not iCloud, so only one tool syncs the files.

## Conflicts

**What happens when I edit the same note on two devices?**
Vaultline merges the two versions against their last common version, line by line. Notes, canvases, bases and settings files are merged. If edits overlap and cannot be merged, both versions are kept and the second one gets "(conflict ...)" in its name. Nothing is overwritten.

**How do I resolve it?**
Run **Resolve a file changed on two devices** and choose the lines to keep.

**Is sync real time?**
No. Changes arrive at the next sync, which runs at startup, shortly after a change, and on a schedule. The optional live link between your devices makes this faster when both are open.

## History

**How long are old versions kept?**
Every version for 1 day, hourly versions for 1 week and daily versions for 30 days. You can change the 30 days in settings (`retentionDays` in the CLI; at least 1).

**How do I get a file or the vault back?**
In Obsidian, use **Show version history of the current file**, **Restore deleted files**, or **Restore the vault or a folder to an earlier time**. Without Obsidian, see [Restore and the command line](restore-cli.md).

**Does a mass deletion sync?**
A sync that would delete more than 10 files and more than half of the vault is refused unless you force it.

## What the storage provider sees

Everything is encrypted on your device before upload.

| The provider can see | The provider cannot see |
| --- | --- |
| How many objects there are | File contents |
| Their sizes | File names and folder names |
| When they were written | Device names |
| The vault settings file (`vault.json`), which holds your vault key wrapped with your passphrase | Your passphrase |

Your passphrase protects the vault key. If you lose it, nobody can decrypt your data, including you. Details are in the upstream [Security](../Security.md) document.
