# For storage admins

You've been sent this page because someone is setting up **Sentinel Ops** and
wants backups kept off the server, or its logs stored elsewhere. Do the sections
they asked for.

## Backup storage

Sentinel Ops copies its backups with [restic](https://restic.net), which
encrypts them on the server before they leave. You provide somewhere to put
them; you never see the contents.

There are two kinds of copy, and the deployer may ask for either or both:

| Copy | What to provide |
|---|---|
| **Secondary**: another medium on site | a mounted disk or NAS share on the server, e.g. `/mnt/backup/sentinel-ops`, writable by root |
| **Offsite**: remote or cloud | an S3-compatible bucket (AWS S3, Backblaze B2, MinIO, Wasabi, …), or an SFTP account |

### S3 bucket

1. Create a **dedicated bucket**, e.g. `sentinel-ops-backups-prod`, in the region
   you want. Block public access.
2. Create a **dedicated identity** (an IAM user or an access key scoped to the
   bucket) with only:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
         "Resource": "arn:aws:s3:::sentinel-ops-backups-prod" },
       { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
         "Resource": "arn:aws:s3:::sentinel-ops-backups-prod/*" }
     ]
   }
   ```

   `DeleteObject` is needed: restic removes snapshots past their retention.
3. Don't add a lifecycle rule that deletes or moves objects to cold storage
   (Glacier). restic manages its own retention and needs to read its files back.
4. Size: roughly the database plus uploaded files, then growing slowly, because
   restic only stores what changed.

### SFTP or NAS

- **SFTP:** a dedicated account with a home directory, and the server's SSH key
  allowed to log in. The deployer sends you the server's public key.
- **NAS:** mount the share on the server (e.g. in `/etc/fstab`) so it is there
  after a reboot.

### Send back

| Item | Example | Secret |
|---|---|---|
| Repository URL | `s3:s3.eu-west-1.amazonaws.com/sentinel-ops-backups-prod/prod`, `sftp:backup@host:/srv/sentinel-ops`, `/mnt/backup/sentinel-ops` | no |
| Credentials | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (or `B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY`) | **yes** |

The deployer also creates a **repository password**, which encrypts the backups.
It is needed to restore. Store it in the team password manager too, outside the
server: if the server is lost, nothing can be restored without it.

**Later:** to rotate the credentials, create the new key first, send it, and
remove the old one once the deployer confirms (`sentinel-ops remote <role>
configure`).

## Log storage

By default Sentinel Ops keeps its container logs in its own database. The deployer
may ask for them to go elsewhere.

### BigQuery

1. A Google Cloud **project with billing enabled**. Note its **project ID** and
   **project number** (on the project dashboard).
2. Enable the **BigQuery API**.
3. **IAM → Service accounts → Create service account**, e.g. `sentinel-ops-logs`,
   with the BigQuery roles from the
   [Supabase reference](https://supabase.com/docs/reference/self-hosting-analytics/introduction)
   (BigQuery Admin on the project covers them).
4. On the service account: **Keys → Add key → JSON**. A file downloads.
5. Set a **table expiration** on the dataset Logflare creates (e.g. 30 days):
   Sentinel Ops' own log retention doesn't apply to BigQuery.

**Send back:** project ID, project number (not secret), and the JSON key file
(**secret**, through the password manager or a one-time share).

### Another Postgres

1. A database (e.g. `sentinel_logs`) and a user that can create a schema in it, or
   an existing `_analytics` schema the user can create tables in.
2. Allow connections from the Sentinel Ops server's address.

**Send back:** a URL, `postgresql://user:password@host:5432/sentinel_logs`
(add `?sslmode=require` for TLS). **Secret.**
