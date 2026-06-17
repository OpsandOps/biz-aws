# AWS S3 Bucket Creation & Mounting S3 as a Filesystem on EC2

A complete guide for creating an S3 bucket via the AWS Management Console and mounting it as a filesystem on an EC2 instance using **Mountpoint for Amazon S3** — the high-performance, open-source FUSE client purpose-built for S3.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Create an S3 Bucket (Management Console)](#3-create-an-s3-bucket-management-console)
4. [Configure Bucket Properties](#4-configure-bucket-properties)
5. [Create an IAM Role for EC2 S3 Access](#5-create-an-iam-role-for-ec2-s3-access)
6. [Attach the IAM Role to Your EC2 Instance](#6-attach-the-iam-role-to-your-ec2-instance)
7. [Install Mountpoint for Amazon S3](#7-install-mountpoint-for-amazon-s3)
8. [Mount the S3 Bucket on EC2](#8-mount-the-s3-bucket-on-ec2)
9. [Configure Automatic Mount on Boot](#9-configure-automatic-mount-on-boot)
10. [Backup Workflow — Sync Data to S3](#10-backup-workflow--sync-data-to-s3)
11. [Verify the Mount & Backup](#11-verify-the-mount--backup)
12. [Optional — S3 Lifecycle & Cost Optimization](#12-optional--s3-lifecycle--cost-optimization)
13. [Optional — S3 Versioning for Backup History](#13-optional--s3-versioning-for-backup-history)
14. [Optional — Cross-Region Replication](#14-optional--cross-region-replication)
15. [Troubleshooting](#15-troubleshooting)
16. [Cleaning Up / Cost Management](#16-cleaning-up--cost-management)

---

## 1. Overview

### What is Mountpoint for Amazon S3?

Mountpoint for Amazon S3 is an open-source FUSE client that mounts an S3 bucket as a local directory on your Linux instance. It delivers up to **8 Gbps** throughput and is purpose-built for applications that need high read throughput and sequential write patterns — ideal for backup workloads.

### Architecture

```
┌──────────────────────────────────────────────────────┐
│                    EC2 Instance                       │
│                                                      │
│  /mnt/s3-backup  ──────►  Mountpoint for S3 (FUSE)  │
│                                │                     │
│  /var/www/static-site ──┐     │                     │
│  /var/lib/mysql ────────┤     │                     │
│                         │     │                     │
│      rsync / sync ◄─────┘     │                     │
│                               │                     │
└───────────────────────────────┼─────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │                       │
                    │   S3 Bucket           │
                    │   ec2-backup-bucket    │
                    │                       │
                    │  ├─ www-backup/       │
                    │  ├─ db-backup/        │
                    │  └─ config-backup/    │
                    │                       │
                    └───────────────────────┘
```

### Mountpoint vs. Alternatives

| Feature | Mountpoint for S3 | s3fs | S3 File Gateway |
|---|---|---|---|
| **Performance** | Up to 8 Gbps | Limited (~100s MB/s) | Good (cached) |
| **Consistency** | Strong (read-after-write) | Eventual | Strong |
| **Setup complexity** | Low | Low | High (appliance) |
| **Cost** | Free (S3 storage only) | Free | Gateway hourly fee |
| **POSIX support** | Subset (optimized for S3) | Full | Full (NFS/SMB) |
| **Best for** | Backup, reads, sequential writes | General-purpose | Enterprise NFS |

> **Why Mountpoint?** It's the AWS-recommended way to mount S3 on EC2. It's fast, simple, and free.

---

## 2. Prerequisites

| Requirement | Details |
|---|---|
| **AWS Account** | Active account with console access |
| **EC2 Instance** | Running Ubuntu 22.04/24.04 instance (see [EC2 guide](../hosting-static-website-on-ec2.md)) |
| **SSH Access** | Key pair and ability to connect to EC2 |
| **Region** | S3 bucket in the same region as EC2 for zero transfer costs |

---

## 3. Create an S3 Bucket (Management Console)

### 3.1 Navigate to S3

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Search for **S3** in the services search bar
3. Click **S3** to open the S3 dashboard

### 3.2 Start Bucket Creation

1. Click the **Create bucket** button

### 3.3 General Configuration

| Setting | Value | Notes |
|---|---|---|
| **Bucket name** | `ec2-backup-bucket-yourname` | Must be globally unique across all AWS accounts |
| **AWS Region** | `US East (N. Virginia) us-east-1` | Same region as your EC2 instance |

> **Naming rules:** 3–63 characters, lowercase letters, numbers, hyphens (no underscores), must start with letter or number.

### 3.4 Object Ownership

| Setting | Value |
|---|---|
| **Object Ownership** | **ACLs disabled (recommended)** — Bucket owner enforced |

This ensures you (the bucket owner) have full control over all objects.

### 3.5 Block Public Access Settings

| Setting | Value |
|---|---|
| **Block all public access** | **Checked (Keep all 4 checkboxes ON)** |
| **Acknowledge** | Check "I acknowledge that the current settings might result in..." |

> For a backup bucket, there is **no reason** to allow public access. Keep it locked down.

### 3.6 Bucket Versioning

| Setting | Value |
|---|---|
| **Bucket Versioning** | **Enable** |

> Enabling versioning protects against accidental deletes and allows you to retrieve previous backup versions. See [Section 13](#13-optional--s3-versioning-for-backup-history).

### 3.7 Default Encryption

| Setting | Value |
|---|---|
| **Encryption type** | **Server-side encryption with Amazon S3 managed keys (SSE-S3)** |
| **Bucket Key** | **Enable** |

> SSE-S3 is free and transparent. For stricter compliance, use **SSE-KMS** with a customer-managed key (incurs KMS API costs).

### 3.8 Advanced Settings

| Setting | Value |
|---|---|
| **Object Lock** | **Disable** (unless you need WORM compliance) |

### 3.9 Create the Bucket

Review all settings and click **Create bucket**. You should see your new bucket in the S3 bucket list.

---

## 4. Configure Bucket Properties

### 4.1 Create Folder Structure (Optional but Recommended)

1. Click on your bucket name → **Objects** tab
2. Click **Create folder**
3. Create the following folders:

| Folder | Purpose |
|---|---|
| `www-backup/` | Website files backup |
| `db-backup/` | Database dumps from RDS |
| `config-backup/` | Nginx configs, environment files |
| `logs/` | Application and access logs |

### 4.2 Enable Server Access Logging (Recommended for Audit)

1. Go to your bucket → **Properties** tab
2. Scroll to **Server access logging**
3. Click **Edit**
4. Set:
   - **Enable**: Yes
   - **Target bucket**: Create a separate logging bucket (e.g., `ec2-backup-bucket-yourname-logs`)
   - **Target prefix**: `access-logs/`
5. Click **Save changes**

### 4.3 Enable Default Encryption (Verify)

1. Go to **Properties** tab
2. Scroll to **Default encryption**
3. Verify:
   - Encryption type: **SSE-S3**
   - Bucket Key: **Enabled**

---

## 5. Create an IAM Role for EC2 S3 Access

Using an IAM instance profile is the **most secure** way to grant EC2 access to S3 — no access keys stored on the instance.

### 5.1 Create the IAM Policy

1. Go to **IAM → Policies → Create policy**
2. Switch to the **JSON** tab
3. Paste the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "MountpointFullAccess",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:HeadBucket"
            ],
            "Resource": [
                "arn:aws:s3:::ec2-backup-bucket-yourname"
            ]
        },
        {
            "Sid": "MountpointObjectAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetObjectVersion",
                "s3:ListMultipartUploadParts",
                "s3:AbortMultipartUpload"
            ],
            "Resource": [
                "arn:aws:s3:::ec2-backup-bucket-yourname/*"
            ]
        },
        {
            "Sid": "MountpointCheckpointAccess",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::ec2-backup-bucket-yourname/.mountpoint-checkpoint/*"
            ]
        }
    ]
}
```

4. Click **Next**
5. Name the policy: `EC2S3BackupPolicy`
6. Click **Create policy**

> **Least privilege:** This policy only grants access to the specific backup bucket, not all S3 buckets.

### 5.2 Create the IAM Role

1. Go to **IAM → Roles → Create role**
2. **Trusted entity type:** AWS service
3. **Use case:** EC2
4. Click **Next**
5. Search for and select: **EC2S3BackupPolicy**
6. Click **Next**
7. **Role name:** `EC2S3BackupRole`
8. **Description:** `Allows EC2 instances to access the S3 backup bucket via Mountpoint`
9. Click **Create role**

### 5.3 Verify the Role

1. Open `EC2S3BackupRole`
2. Under **Permissions**, confirm `EC2S3BackupPolicy` is attached
3. Under **Trust relationships**, confirm the trust policy allows `ec2.amazonaws.com`

---

## 6. Attach the IAM Role to Your EC2 Instance

### 6.1 Via the Management Console

1. Go to **EC2 → Instances**
2. Select your EC2 instance (`static-web-server`)
3. Click **Actions → Security → Modify IAM role**
4. Select **EC2S3BackupRole**
5. Click **Update IAM role**

### 6.2 Via the AWS CLI

```bash
aws ec2 associate-iam-instance-profile \
    --instance-id i-0123456789abcdef0 \
    --iam-instance-profile Name=EC2S3BackupRole
```

### 6.3 Verify on the Instance

SSH into your EC2 instance and test:

```bash
# Verify the instance can access S3
aws sts get-caller-identity

# Should show the IAM role ARN
# List objects in the bucket
aws s3 ls s3://ec2-backup-bucket-yourname/
```

> If `aws` CLI is not installed: `sudo apt install awscli -y`

---

## 7. Install Mountpoint for Amazon S3

SSH into your EC2 instance and run the following commands.

### 7.1 Install Prerequisites

```bash
sudo apt update -y
sudo apt install -y fuse3 libfuse3-dev build-essential pkg-config libssl-dev clang git
```

### 7.2 Download and Install Mountpoint

**Option A — Pre-built Binary (Recommended)**

```bash
# Download the latest release (check https://github.com/awslabs/mountpoint-s3/releases for latest)
MOUNTPOINT_VERSION="1.17.1"

# Download the .deb package
wget https://s3.amazonaws.com/mountpoint-s3-release/latest/x66_64/mount-s3.deb

# install
sudo apt-get install -y ./mount-s3.deb



# Fix any missing dependencies
sudo apt-get install -f -y
```


### 7.3 Verify Installation

```bash
mount-s3 --version
```

Expected output:
```
mount-s3 1.17.1
```

### 7.4 Check FUSE is Working

```bash
fusermount3 -V
```

---

## 8. Mount the S3 Bucket on EC2

### 8.1 Create the Mount Point

```bash
sudo mkdir -p /mnt/s3-backup
sudo chown ubuntu:ubuntu /mnt/s3-backup
```

### 8.2 Mount the Bucket

```bash
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup
```

If you want to mount a specific prefix (folder):

```bash
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup --prefix www-backup/
```

### 8.3 Mount with Additional Options

```bash
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup \
    --region us-east-1 \
    --allow-delete \
    --allow-overwrite \
    --metadata-ttl 60 \
    --log-directory /var/log/mountpoint-s3
```

| Flag | Purpose |
|---|---|
| `--region` | Explicit region (auto-detected if omitted) |
| `--allow-delete` | Allow deleting objects via the mount |
| `--allow-overwrite` | Allow overwriting existing objects |
| `--metadata-ttl` | Cache metadata for N seconds (reduces S3 LIST calls) |
| `--log-directory` | Write Mountpoint logs for debugging |
| `--prefix` | Mount only a specific folder within the bucket |
| `--read-only` | Mount as read-only (safer for restores) |
| `--thread-count` | Number of threads for parallel I/O (default: number of CPUs) |

### 8.4 Verify the Mount

```bash
# Check mount status
mount | grep s3-backup

# List contents
ls -la /mnt/s3-backup/

# Check disk usage (shows S3 bucket size)
df -h /mnt/s3-backup/
```

Expected `mount` output:
```
mount-s3 on /mnt/s3-backup type fuse (rw,nosuid,nodev,...)
```

### 8.5 Unmount When Done

```bash
# Graceful unmount
fusermount3 -u /mnt/s3-backup

# Force unmount (if graceful fails)
fusermount3 -uz /mnt/s3-backup
```

> **Never use `umount` or `kill -9`** — always use `fusermount3` to avoid data corruption.

---

## 9. Configure Automatic Mount on Boot

### 9.1 Create a Systemd Service

```bash
sudo nano /etc/systemd/system/mount-s3-backup.service
```

Paste:

```ini
[Unit]
Description=Mount S3 Backup Bucket via Mountpoint
After=network-online.target cloud-config.service
Wants=network-online.target

[Service]
Type=forking
ExecStartPre=/bin/mkdir -p /mnt/s3-backup
ExecStart=/usr/bin/mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup \
    --allow-delete \
    --allow-overwrite \
    --metadata-ttl 60 \
    --log-directory /var/log/mountpoint-s3
ExecStop=/usr/bin/fusermount3 -u /mnt/s3-backup
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 9.2 Enable and Start the Service

```bash
# Create log directory
sudo mkdir -p /var/log/mountpoint-s3
sudo chown ubuntu:ubuntu /var/log/mountpoint-s3

# Reload systemd
sudo systemctl daemon-reload

# Enable on boot
sudo systemctl enable mount-s3-backup.service

# Start now
sudo systemctl start mount-s3-backup.service

# Check status
sudo systemctl status mount-s3-backup.service
```

### 9.3 Verify Auto-Mount on Reboot

```bash
sudo reboot
# Wait ~30 seconds, then reconnect
ssh -i ~/Downloads/my-ec2-key.pem ubuntu@54.210.100.50

mount | grep s3-backup
```

---

## 10. Backup Workflow — Sync Data to S3

### 10.1 Backup Website Files

```bash
# One-time sync of website files to S3 via the mount
rsync -av --delete /var/www/static-site/ /mnt/s3-backup/www-backup/

# Or use cp for a simple copy
cp -r /var/www/static-site/* /mnt/s3-backup/www-backup/
```

> **Note:** Mountpoint is optimized for sequential writes. `rsync` and `cp` work well. Avoid random-write patterns.

### 10.2 Backup Nginx Configuration

```bash
mkdir -p /mnt/s3-backup/config-backup/nginx
cp -r /etc/nginx/sites-available/ /mnt/s3-backup/config-backup/nginx/sites-available/
cp -r /etc/nginx/sites-enabled/ /mnt/s3-backup/config-backup/nginx/sites-enabled/
cp /etc/nginx/nginx.conf /mnt/s3-backup/config-backup/nginx/
```

### 10.3 Backup Database (RDS → S3)

```bash
# Create a database dump
mkdir -p /mnt/s3-backup/db-backup
mysqldump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" \
    | gzip > /mnt/s3-backup/db-backup/website_db_$(date +%Y%m%d_%H%M%S).sql.gz

# Verify the dump was written
ls -la /mnt/s3-backup/db-backup/
```

### 10.4 Automate Backups with a Cron Job

```bash
# Edit crontab
crontab -e
```

Add these scheduled tasks:

```cron
# ┌───────────── minute (0–59)
# │ ┌───────────── hour (0–23)
# │ │ ┌───────────── day of month (1–31)
# │ │ │ ┌───────────── month (1–12)
# │ │ │ │ ┌───────────── day of week (0–6, Sun=0)
# │ │ │ │ │
# │ │ │ │ │

# Daily website backup at 2:00 AM
0 2 * * * rsync -av --delete /var/www/static-site/ /mnt/s3-backup/www-backup/ >> /var/log/s3-backup-www.log 2>&1

# Daily Nginx config backup at 2:30 AM
30 2 * * * mkdir -p /mnt/s3-backup/config-backup/nginx && cp -r /etc/nginx/sites-available/ /etc/nginx/sites-enabled/ /etc/nginx/nginx.conf /mnt/s3-backup/config-backup/nginx/ >> /var/log/s3-backup-config.log 2>&1

# Daily database backup at 3:00 AM
0 3 * * * mkdir -p /mnt/s3-backup/db-backup && mysqldump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" | gzip > /mnt/s3-backup/db-backup/website_db_$(date +\%Y\%m\%d_\%H\%M\%S).sql.gz >> /var/log/s3-backup-db.log 2>&1
```

> **Important:** In crontab, `%` must be escaped as `\%`.

### 10.5 Automate Backups with a Shell Script (More Robust)

Create `/usr/local/bin/s3-backup.sh`:

```bash
#!/bin/bash
set -euo pipefail

# ─── Configuration ──────────────────────────────────────────
S3_MOUNT="/mnt/s3-backup"
WEBSITE_DIR="/var/www/static-site"
DB_HOST="${DB_HOST:-}"
DB_USER="${DB_USER:-admin}"
DB_PASS="${DB_PASS:-}"
DB_NAME="${DB_NAME:-website_db}"
LOG_FILE="/var/log/s3-backup.log"
RETENTION_DAYS=30

# ─── Logging ────────────────────────────────────────────────
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# ─── Pre-flight Checks ──────────────────────────────────────
if ! mountpoint -q "$S3_MOUNT"; then
    log "ERROR: S3 mount not active at $S3_MOUNT"
    exit 1
fi

# ─── Backup Website Files ───────────────────────────────────
log "Starting website backup..."
rsync -av --delete "$WEBSITE_DIR/" "$S3_MOUNT/www-backup/" >> "$LOG_FILE" 2>&1
log "Website backup complete."

# ─── Backup Nginx Configuration ─────────────────────────────
log "Starting Nginx config backup..."
mkdir -p "$S3_MOUNT/config-backup/nginx"
cp -r /etc/nginx/sites-available/ "$S3_MOUNT/config-backup/nginx/"
cp -r /etc/nginx/sites-enabled/   "$S3_MOUNT/config-backup/nginx/"
cp /etc/nginx/nginx.conf           "$S3_MOUNT/config-backup/nginx/"
log "Nginx config backup complete."

# ─── Backup Database ────────────────────────────────────────
if [[ -n "$DB_HOST" ]]; then
    log "Starting database backup..."
    mkdir -p "$S3_MOUNT/db-backup"
    DUMP_FILE="$S3_MOUNT/db-backup/website_db_$(date '+%Y%m%d_%H%M%S').sql.gz"
    mysqldump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" | gzip > "$DUMP_FILE"
    log "Database backup complete: $DUMP_FILE"
fi

# ─── Cleanup Old Database Backups ───────────────────────────
log "Cleaning up backups older than $RETENTION_DAYS days..."
find "$S3_MOUNT/db-backup/" -name "*.sql.gz" -mtime +"$RETENTION_DAYS" -delete
log "Cleanup complete."

log "All backups finished successfully."
```

Set permissions and schedule:

```bash
sudo chmod +x /usr/local/bin/s3-backup.sh
sudo touch /var/log/s3-backup.log
sudo chown ubuntu:ubuntu /var/log/s3-backup.log

# Add to crontab (daily at 2 AM)
(crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/s3-backup.sh") | crontab -
```

---

## 11. Verify the Mount & Backup

### 11.1 Verify Mount is Active

```bash
# Check if the path is a mount point
mountpoint -q /mnt/s3-backup && echo "MOUNTED" || echo "NOT MOUNTED"

# Show mount details
findmnt /mnt/s3-backup
```

### 11.2 Verify Backup Files in S3

From the EC2 instance (via the mount):

```bash
ls -lR /mnt/s3-backup/
```

From the **AWS Console**:

1. Go to **S3 → ec2-backup-bucket-yourname**
2. Browse the folder structure
3. Verify files exist with correct sizes and timestamps

From the **AWS CLI**:

```bash
aws s3 ls s3://ec2-backup-bucket-yourname/www-backup/
aws s3 ls s3://ec2-backup-bucket-yourname/db-backup/
aws s3 ls s3://ec2-backup-bucket-yourname/config-backup/ --recursive
```

### 11.3 Test Backup Restore

```bash
# Restore a website file from S3
cp /mnt/s3-backup/www-backup/index.html /var/www/static-site/index.html.restored

# Restore a database dump
gunzip < /mnt/s3-backup/db-backup/website_db_20260616_030000.sql.gz | \
    mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME"
```

---

## 12. Optional — S3 Lifecycle & Cost Optimization

### 12.1 Create a Lifecycle Rule

Move older backups to cheaper storage classes automatically:

1. Go to **S3 → ec2-backup-bucket-yourname → Management** tab
2. Click **Create lifecycle rule**
3. Configure:

| Setting | Value |
|---|---|
| **Rule name** | `backup-lifecycle` |
| **Scope** | Limit to prefix: `db-backup/` |
| **Transition after 30 days** | Move to S3 Standard-IA (Infrequent Access) |
| **Transition after 90 days** | Move to S3 Glacier Instant Retrieval |
| **Expire after 365 days** | Permanently delete |

### 12.2 Cost Comparison

| Storage Class | First 30 days | 30–90 days | 90+ days | Retrieval |
|---|---|---|---|---|
| **S3 Standard** | $0.023/GB | — | — | Free |
| **S3 Standard-IA** | — | $0.0125/GB | — | $0.01/GB |
| **S3 Glacier Instant** | — | — | $0.004/GB | $0.03/GB |
| **S3 Glacier Deep Archive** | — | — | $0.00099/GB | $0.02/GB (12hr) |

> For a 20 GB backup bucket with lifecycle rules: ~$0.35/month after 90 days.

### 12.3 Via AWS CLI

```bash
# Create lifecycle configuration JSON
cat > lifecycle.json << 'EOF'
{
    "Rules": [
        {
            "ID": "backup-lifecycle",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "db-backup/"
            },
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER_IR"
                }
            ],
            "Expiration": {
                "Days": 365
            }
        }
    ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
    --bucket ec2-backup-bucket-yourname \
    --lifecycle-configuration file://lifecycle.json
```

---

## 13. Optional — S3 Versioning for Backup History

Versioning was enabled in [Section 3.6](#36-bucket-versioning). Here's how to use it.

### 13.1 How Versioning Works

Every write creates a new version. Deleting an object adds a **delete marker** instead of removing data. You can recover any previous version.

### 13.2 List Object Versions

```bash
aws s3api list-object-versions \
    --bucket ec2-backup-bucket-yourname \
    --prefix db-backup/
```

### 13.3 Restore a Previous Version

```bash
# Find the version ID
aws s3api list-object-versions \
    --bucket ec2-backup-bucket-yourname \
    --prefix www-backup/index.html

# Copy a specific version back
aws s3api copy-object \
    --bucket ec2-backup-bucket-yourname \
    --copy-source "ec2-backup-bucket-yourname/www-backup/index.html?versionId=YOUR_VERSION_ID" \
    --key "www-backup/index.html"
```

### 13.4 Delete Old Versions (Reduce Cost)

```bash
# Remove all non-current versions older than 90 days
aws s3api delete-objects \
    --bucket ec2-backup-bucket-yourname \
    --delete "$(aws s3api list-object-versions \
        --bucket ec2-backup-bucket-yourname \
        --query 'Versions[?LastModified<=`2026-03-18`].{Key:Key,VersionId:VersionId}' \
        --output json)"
```

---

## 14. Optional — Cross-Region Replication

Protect against regional outages by replicating backups to another AWS region.

### 14.1 Prerequisites

- Versioning must be enabled on **both** source and destination buckets
- An IAM role with replication permissions
- Destination bucket in a different region (e.g., `us-west-2`)

### 14.2 Create the Destination Bucket

1. Create `ec2-backup-bucket-yourname-replica` in **us-west-2**
2. Enable versioning
3. Block all public access

### 14.3 Create a Replication IAM Role

Create a policy `S3ReplicationPolicy`:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetReplicationConfiguration",
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::ec2-backup-bucket-yourname"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObjectVersionForReplication",
                "s3:GetObjectVersionAcl"
            ],
            "Resource": "arn:aws:s3:::ec2-backup-bucket-yourname/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ReplicateObject",
                "s3:ReplicateDelete",
                "s3:ReplicateTags",
                "s3:ObjectOwnerOverrideToBucketOwner"
            ],
            "Resource": "arn:aws:s3:::ec2-backup-bucket-yourname-replica/*"
        }
    ]
}
```

Create role `S3ReplicationRole` with this policy and a trust relationship for `s3.amazonaws.com`.

### 14.4 Configure Replication

1. Go to **S3 → ec2-backup-bucket-yourname → Management** tab
2. Click **Replication rules → Create replication rule**
3. Configure:

| Setting | Value |
|---|---|
| **Rule name** | `cross-region-backup` |
| **Scope** | Whole bucket |
| **Destination** | `ec2-backup-bucket-yourname-replica` in `us-west-2` |
| **IAM role** | `S3ReplicationRole` |
| **Storage class** | S3 Standard (or Glacier for cost savings) |

4. Click **Save**

---

## 15. Troubleshooting

### Mount Fails — "Transport endpoint is not connected"

```bash
# Force unmount and remount
fusermount3 -uz /mnt/s3-backup
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup
```

### Permission Denied on S3 Operations

```bash
# Verify IAM role is attached
aws sts get-caller-identity

# Verify S3 access
aws s3 ls s3://ec2-backup-bucket-yourname/

# Check the IAM policy includes the bucket ARN
aws iam get-role-policy --role-name EC2S3BackupRole --policy-name EC2S3BackupPolicy
```

### Mountpoint Binary Not Found

```bash
# Check if installed
which mount-s3

# Check common install locations
ls /usr/local/bin/mount-s3 /usr/bin/mount-s3

# Reinstall if missing
wget "https://github.com/awslabs/mountpoint-s3/releases/latest/download/mount-s3-1.17.1-x86_64-Ubuntu22.04.deb"
sudo dpkg -i mount-s3-*.deb
```

### FUSE Errors

```bash
# Check FUSE is installed
dpkg -l | grep fuse

# Install if missing
sudo apt install -y fuse3 libfuse3-dev

# Check kernel FUSE module
lsmod | grep fuse
```

### Slow Write Performance

```bash
# Increase thread count for parallel uploads
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup --thread-count 32

# Use multipart upload threshold (default 64MB)
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup --part-size 134217728
```

### Bucket Not Found / Access Denied

```bash
# Verify the bucket exists and is in the correct region
aws s3api get-bucket-location --bucket ec2-backup-bucket-yourname

# Verify the bucket policy does not block access
aws s3api get-bucket-policy --bucket ec2-backup-bucket-yourname
```

### Crontab Not Running

```bash
# Check cron service
sudo systemctl status cron

# Verify crontab entries
crontab -l

# Check cron logs
sudo grep CRON /var/log/syslog | tail -20
```

---

## 16. Cleaning Up / Cost Management

### Unmount and Disable the Service

```bash
# Stop the systemd service
sudo systemctl stop mount-s3-backup.service
sudo systemctl disable mount-s3-backup.service

# Unmount
fusermount3 -u /mnt/s3-backup
```

### Empty the S3 Bucket (Required Before Deletion)

```bash
# Delete all objects (including versions if versioning is enabled)
aws s3 rm s3://ec2-backup-bucket-yourname --recursive

# If versioning was enabled, delete all versions and delete markers
aws s3api delete-objects \
    --bucket ec2-backup-bucket-yourname \
    --delete "$(aws s3api list-object-versions \
        --bucket ec2-backup-bucket-yourname \
        --output json --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}')"

aws s3api delete-objects \
    --bucket ec2-backup-bucket-yourname \
    --delete "$(aws s3api list-object-versions \
        --bucket ec2-backup-bucket-yourname \
        --output json --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}')"
```

### Delete the S3 Bucket

```bash
aws s3api delete-bucket --bucket ec2-backup-bucket-yourname
```

### Delete IAM Resources

```bash
# Detach policy from role
aws iam detach-role-policy --role-name EC2S3BackupRole --policy-arn arn:aws:iam::123456789012:policy/EC2S3BackupPolicy

# Delete the role
aws iam delete-role --role-name EC2S3BackupRole

# Delete the policy
aws iam delete-policy --policy-arn arn:aws:iam::123456789012:policy/EC2S3BackupPolicy
```

### Estimated Monthly Cost

| Resource | Specification | Monthly Cost |
|---|---|---|
| S3 Standard (20 GB) | $0.023/GB | $0.46 |
| S3 Standard-IA (10 GB lifecycle) | $0.0125/GB | $0.13 |
| S3 PUT/POST/LIST (10,000 requests) | $0.005/1,000 | $0.05 |
| S3 GET (50,000 requests) | $0.0004/1,000 | $0.02 |
| Data transfer (same region) | Free | $0.00 |
| **Total** | | **~$0.66/month** |

> With lifecycle rules moving older backups to Glacier: even cheaper.

---

## Quick Reference — Command Cheat Sheet

```bash
# ════════════════════════════════════════════════════════════
#  MOUNTPOINT OPERATIONS
# ════════════════════════════════════════════════════════════

# Mount bucket
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup

# Mount with options
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup \
    --allow-delete --allow-overwrite --metadata-ttl 60

# Mount read-only
mount-s3 ec2-backup-bucket-yourname /mnt/s3-backup --read-only

# Unmount
fusermount3 -u /mnt/s3-backup

# Check mount
mount | grep s3-backup
mountpoint -q /mnt/s3-backup && echo "MOUNTED" || echo "NOT MOUNTED"

# ════════════════════════════════════════════════════════════
#  BACKUP OPERATIONS
# ════════════════════════════════════════════════════════════

# Sync website files
rsync -av --delete /var/www/static-site/ /mnt/s3-backup/www-backup/

# Dump database to S3
mysqldump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" \
    | gzip > /mnt/s3-backup/db-backup/website_db_$(date +%Y%m%d).sql.gz

# Copy Nginx config
cp -r /etc/nginx/ /mnt/s3-backup/config-backup/nginx/

# Run backup script
/usr/local/bin/s3-backup.sh

# ════════════════════════════════════════════════════════════
#  RESTORE OPERATIONS
# ════════════════════════════════════════════════════════════

# Restore website files
rsync -av /mnt/s3-backup/www-backup/ /var/www/static-site/

# Restore database
gunzip < /mnt/s3-backup/db-backup/website_db_20260616.sql.gz | \
    mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME"

# Restore Nginx config
cp -r /mnt/s3-backup/config-backup/nginx/ /etc/nginx/

# ════════════════════════════════════════════════════════════
#  S3 CLI OPERATIONS
# ════════════════════════════════════════════════════════════

# List bucket contents
aws s3 ls s3://ec2-backup-bucket-yourname/ --recursive

# Get bucket size
aws s3api list-objects-v2 --bucket ec2-backup-bucket-yourname \
    --query "sum(Contents[].Size)" --output text

# Download a file locally
aws s3 cp s3://ec2-backup-bucket-yourname/db-backup/website_db_20260616.sql.gz ./

# Sync S3 to local (disaster recovery)
aws s3 sync s3://ec2-backup-bucket-yourname/ ./local-restore/
```
