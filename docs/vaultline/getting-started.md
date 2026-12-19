# Getting started

You need a bucket and an access key first. See [Set up Cloudflare R2](setup-r2.md).

## Before you start

- **Obsidian 1.13.1 or later** on every device.
- **One sync tool only.** Do not keep the vault in iCloud Drive, Dropbox, OneDrive or Obsidian Sync at the same time.
- **A passphrase.** See below.

## Passphrase

Your passphrase protects the vault key. Without it nobody can decrypt your synced data, and there is no recovery. Lost passphrase means lost data.

- Use at least 8 characters. A long random one is better. The setup form can suggest one.
- Store it in a password manager before you finish setup.
- Every device needs it once, when it joins.

## Install

There is no release of Vaultline yet. Until there is one, build the plugin yourself. When a release exists, you can use BRAT.

### Manual install from a local build

1. Install Node.js 22.18 or later.
2. Get the code and build it:

   ```sh
   git clone https://github.com/ohessel/obsidian-vaultline.git
   cd obsidian-vaultline
   git checkout vaultline
   npm ci --ignore-scripts
   npm run build
   ```

3. The build writes to `dist/`. For the plugin, you need `main.js`, `manifest.json` and `styles.css`. (`dist/coffer.js` is the command line tool, see [Restore and the command line](restore-cli.md).)
4. Create the folder `.obsidian/plugins/vaultline/` inside your vault.
5. Copy the three files into it.
6. In Obsidian, open **Settings, Community plugins**, reload the list, and turn the plugin on.

### With BRAT, once a release exists

1. Install the community plugin BRAT.
2. In BRAT, choose **Add beta plugin** and enter `ohessel/obsidian-vaultline`.
3. Enable the plugin under **Community plugins**.

The plugin id is `vaultline`. In-app texts and some command names may still say "Coffer" for now. This guide uses the Coffer names where the app does.

## First device (Mac)

1. In Obsidian, open the command palette and run **Coffer: Set up sync**.
2. Choose **This is my first device**.
3. Choose **Cloudflare R2**. Enter the Account ID, the bucket, the Access Key ID and the Secret Access Key. Enter a **Folder in bucket** if you share the bucket between vaults.
4. The plugin tests the storage before it continues.
5. Enter the passphrase.
6. Wait for the first sync to finish.
7. Choose **Copy setup link**. You can copy it again later under **Settings, Coffer, Add another device**.

## More devices

The setup link carries the storage details. It is encrypted with your passphrase, so protect it like a password.

### iPhone or iPad

1. Install Obsidian and make a new, empty vault. Choose the location **On My iPhone**, not iCloud. iCloud would sync the same files next to Vaultline.
2. Install the plugin in that vault. With a local build you copy the three files into the vault's plugin folder, for example with the Files app. With BRAT, install BRAT first.
3. Run **Coffer: Set up sync**, choose **I already sync another device**, and paste the link. Send the link to yourself with a method you trust.
4. Enter the passphrase and choose **Connect**.

Use an empty vault on the new device. Do not join with a vault that already has notes.

## Files that are not notes

By default Obsidian's file list shows only notes and known file types. Files with other extensions, such as `.bin` or `.zip`, are still synced; they are just hidden in the list. To see them in Obsidian, turn on **Settings → Files and links → Detect all file extensions** on each device.

## What the first sync looks like

- The first device uploads everything. Small notes are packed together, so thousands of notes need only a handful of requests. In our test, 20,000 small notes (about 60 MB) were sent in about a minute on a slow connection.
- A new device downloads everything. It takes a similar time, and larger files take longer.
- After that, a sync sends and receives only what changed. An idle sync takes a few seconds.
- Dot files and dot folders do not sync, except the Obsidian settings folder, which is merged across devices without the workspace layout.
- Files over the size limit stay where they are. The limit is 500 MB on desktop and 200 MB on mobile by default.

Next: [FAQ](faq.md).
