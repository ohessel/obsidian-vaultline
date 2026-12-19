# Set up Cloudflare R2

Vaultline needs an S3-compatible bucket. This guide uses Cloudflare R2. It takes about 10 minutes.

## Free tier

R2 is free up to these amounts per month:

| What | Free amount |
| --- | --- |
| Storage | 10 GB |
| Write operations (Class A) | 1 million |
| Read operations (Class B) | 10 million |

A notes vault uses a small part of this. Cloudflare asks for a payment method when you activate R2, even for the free tier. Check Cloudflare's pricing page for current numbers.

## 1. Activate R2

1. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com), or create a free account.
2. Open **R2 Object Storage** in the sidebar and activate it.

## 2. Create the bucket

1. Select **Create bucket**.
2. Enter a name, for example `my-vaults`.
3. Set the location to **Automatic**, with a location hint close to you (for example Western Europe).
4. Leave jurisdiction at none and the storage class at Standard.
5. Create the bucket.

Then leave the bucket's settings at their defaults:

- **Public access: off.** Vaultline needs no public URL, and your data should not be reachable without a key.
- **No custom domain.**
- **No CORS policy.** The app does not need one.
- **No lifecycle rules.** Vaultline removes old data by itself, on its own schedule. A storage rule that deletes objects by age could delete data a vault still needs.

## 3. Create an API token for each device

Create one token per device. If a device is lost, you delete its token and the other devices keep working.

1. Open **R2 Object Storage**, then **Manage API tokens**, then **Create API token**.
2. Name it after the device, for example `vaultline-macbook`.
3. Set the permission to **Object Read & Write**.
4. Under bucket scope, choose **Apply to specific buckets only** and select your bucket.
5. Set a TTL. A token stops working when its TTL ends, and you then need a new one. Choose a long one, or no TTL, for a device you use every day, and note the date in your calendar if you choose a short one.
6. Leave client IP filtering empty and create the token.
7. Cloudflare shows the **Access Key ID** and the **Secret Access Key** once. Copy both into your password manager right away.

Do not use an Admin permission, and do not scope a token to all buckets.

## 4. Find your Account ID

The setup form asks for the Account ID. You find it in either place:

- On the R2 overview page in the dashboard.
- In the S3 endpoint of your bucket. The endpoint is `https://<account-id>.r2.cloudflarestorage.com`, and the Account ID is the first part of the host name.

The setup form also accepts the full S3 endpoint instead of the Account ID.

## 5. Several vaults in one bucket

The setup form has a field **Folder in bucket**. Each vault uses its own folder, so one bucket can hold several vaults. For example, use `notes` for one vault and `work` for another.

- Every device that syncs a vault must use the same folder.
- The token covers the whole bucket, not one folder.

## Values you need later

| Value | Where it comes from |
| --- | --- |
| Account ID | Step 4 |
| Bucket name | Step 2 |
| Folder in bucket | Your choice, optional |
| Access Key ID and Secret Access Key | Step 3 |

Continue with [Getting started](getting-started.md).
