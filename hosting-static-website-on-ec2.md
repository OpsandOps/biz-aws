# Hosting a Static Website on an EC2 Instance

A complete, step-by-step guide to deploying a static website (HTML/CSS/JS) on an Amazon EC2 instance using Nginx.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Launch an EC2 Instance](#2-launch-an-ec2-instance)
3. [Connect to Your EC2 Instance](#3-connect-to-your-ec2-instance)
4. [Update the System & Install Nginx](#4-update-the-system--install-nginx)
5. [Configure Nginx for Your Website](#5-configure-nginx-for-your-website)
6. [Deploy Your Static Website Files](#6-deploy-your-static-website-files)
7. [Configure Security Group (Firewall)](#7-configure-security-group-firewall)
8. [Verify the Website](#8-verify-the-website)
9. [Optional — Bind a Custom Domain](#9-optional--bind-a-custom-domain)
10. [Optional — Enable HTTPS with Let's Encrypt](#10-optional--enable-https-with-lets-encrypt)
11. [Optional — Keep the Server Updated Automatically](#11-optional--keep-the-server-updated-automatically)
12. [Troubleshooting](#12-troubleshooting)
13. [Cleaning Up / Cost Management](#13-cleaning-up--cost-management)

---

## 1. Prerequisites

| Requirement | Details |
|---|---|
| **AWS Account** | An active AWS account with billing enabled ([sign up](https://aws.amazon.com/)) |
| **SSH Key Pair** | An RSA (`.pem`) or ED25519 key pair in the target AWS region |
| **Static Website Files** | Your HTML, CSS, JS, images, etc. ready to upload |
| **SSH Client** | OpenSSH (macOS/Linux) or PuTTY / Windows OpenSSH client |
| **(Optional) Domain Name** | Registered via Route 53, GoDaddy, Namecheap, etc. |

### Create a Key Pair (if you don't have one)

1. Go to **EC2 → Network & Security → Key Pairs**
2. Click **Create key pair**
3. Name it (e.g., `my-ec2-key`)
4. Choose **RSA** and **.pem** (for OpenSSH) or **.ppk** (for PuTTY)
5. Click **Create** — the private key file downloads automatically
6. **Store it securely** and set permissions:

   **Linux / macOS:**
   ```bash
   chmod 400 ~/Downloads/my-ec2-key.pem
   ```

   **Windows (PowerShell):**
   ```powershell
   icacls "$env:USERPROFILE\Downloads\my-ec2-key.pem" /inheritance:r /grant:r "$env:USERNAME:R"
   ```

---

## 2. Launch an EC2 Instance

### Step-by-Step in the AWS Console

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Navigate to **EC2 → Instances → Launch Instance**

### 2.1 Name and Tags

| Field | Suggested Value |
|---|---|
| **Name** | `static-web-server` |
| **Tags** | Add `Environment: Production` (optional) |

### 2.2 Application and OS Images (AMI)

| Option | Recommendation |
|---|---|
| **Quick Start** | **Ubuntu Server 24.04 LTS** (free tier eligible) |
| **Alternative** | Amazon Linux 2023 |

> Ubuntu 24.04 LTS is well-documented and has long-term support until 2029.

### 2.3 Instance Type

| Instance | vCPU | RAM | Free Tier? |
|---|---|---|---|
| **t2.micro** | 1 | 1 GB | Yes (750 hrs/month for 12 months) |
| **t3.micro** | 2 | 1 GB | Yes (750 hrs/month for 12 months) |

> For a low-traffic static site, **t2.micro** is more than sufficient.

### 2.4 Key Pair

Select the key pair you created earlier (e.g., `my-ec2-key`).

### 2.5 Network Settings

| Setting | Value |
|---|---|
| **VPC** | Default |
| **Subnet** | Default (no preference) |
| **Auto-assign public IP** | **Enable** |
| **Security Group** | Create a new one: `static-web-sg` |
| **Inbound Rules** | See table below |

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | `My IP` | Remote access |
| HTTP | TCP | 80 | `0.0.0.0/0` | Web traffic |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Secure web traffic (optional) |

> **Security tip:** Restrict SSH (port 22) to your own IP instead of `0.0.0.0/0`.

### 2.6 Configure Storage

| Setting | Value |
|---|---|
| **Root volume** | 8 GB `gp3` (default, free tier covers up to 30 GB) |

### 2.7 Advanced Details (Optional)

| Setting | Value |
|---|---|
| **IAM instance profile** | None needed for a simple static site |
| **User data** | See below for bootstrapping |

#### Bootstrap Script (User Data)

Paste this into **User Data** to automatically install and start Nginx on first boot:

```bash
#!/bin/bash
apt update -y
apt install nginx -y
systemctl start nginx
systemctl enable nginx
echo "<h1>Hello from EC2!</h1>" > /var/www/html/index.html
```

### 2.8 Launch

Click **Launch Instance**. Wait ~1-2 minutes for the instance state to become **Running** and status checks to pass.

---

## 3. Connect to Your EC2 Instance

### 3.1 Find Your Public IP

1. Go to **EC2 → Instances**
2. Select your instance
3. Note the **Public IPv4 address** (e.g., `54.210.100.50`)

### 3.2 Connect via SSH

**Linux / macOS:**
```bash
ssh -i ~/Downloads/my-ec2-key.pem ubuntu@54.210.100.50
```

**Windows (PowerShell with OpenSSH):**
```powershell
ssh -i "$env:USERPROFILE\Downloads\my-ec2-key.pem" ubuntu@54.210.100.50
```

**Windows (PuTTY):**
1. Convert `.pem` to `.ppk` using **PuTTYgen**
2. Open PuTTY → enter `ubuntu@54.210.100.50`
3. Go to **Connection → SSH → Auth → Credentials** → browse for the `.ppk` file
4. Click **Open**

> If you used **Amazon Linux 2023**, the default user is `ec2-user` instead of `ubuntu`.

### 3.3 Accept the Host Key

On first connection you'll see:
```
The authenticity of host '54.210.100.50' can't be established.
ED25519 key fingerprint is SHA256:xxxxx.
Are you sure you want to continue connecting (yes/no)?
```
Type `yes` and press Enter.

---

## 4. Update the System & Install Nginx

> Skip this section if you used the bootstrap User Data script in Step 2.7.

```bash
# Update package index
sudo apt update -y

# Upgrade installed packages (optional but recommended)
sudo apt upgrade -y

# Install Nginx
sudo apt install nginx -y

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Verify Nginx is running
sudo systemctl status nginx
```

You should see `active (running)` in the output.

---

## 5. Configure Nginx for Your Website

### 5.1 Default Configuration

Nginx's default document root on Ubuntu is:

```
/var/www/html/
```
     

### 5.4 Test and Reload Nginx

```bash
# Test configuration syntax
sudo nginx -t

# Reload Nginx to apply changes
sudo systemctl reload nginx
```

You should see:
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

## 6. Deploy Your Static Website Files

### Option A — Upload via SCP

From your **local machine**:

```bash
# Upload a single file
scp -i ~/Downloads/my-ec2-key.pem ./index.html ubuntu@54.210.100.50:/tmp/

# Upload an entire directory
scp -r -i ~/Downloads/my-ec2-key.pem ./my-website/* ubuntu@54.210.100.50:/tmp/
```

Then on the **EC2 instance**:

```bash
# Create the document root
sudo mkdir -p /var/www/static-site

# Move files into place
sudo cp -r /tmp/* /var/www/static-site/

# Set ownership and permissions
sudo chown -R www-data:www-data /var/www/static-site
sudo chmod -R 755 /var/www/static-site
```

### Option B — Upload via SFTP (FileZilla / WinSCP)

1. Open **FileZilla** or **WinSCP**
2. Host: `54.210.100.50`
3. Username: `ubuntu`
4. Key file: `my-ec2-key.pem`
5. Upload files to `/var/www/static-site/` (you may need to upload to `/tmp/` first, then move via SSH)

### Option C — Clone from a Git Repository

```bash
# Install Git (usually pre-installed on Ubuntu)
sudo apt install git -y

# Clone your repository
sudo git clone https://github.com/your-username/your-repo.git /var/www/static-site/

# Set permissions
sudo chown -R www-data:www-data /var/www/static-site
sudo chmod -R 755 /var/www/static-site
```

### Option D — Pull from S3

```bash
# Install AWS CLI
sudo apt install awscli -y

# Configure credentials (or use an IAM instance profile)
aws configure

# Sync files from S3
sudo aws s3 sync s3://your-website-bucket/ /var/www/static-site/

# Set permissions
sudo chown -R www-data:www-date /var/www/static-site
sudo chmod -R 755 /var/www/static-site
```

---

## 7. Configure Security Group (Firewall)

If you didn't set up the security group during launch, configure it now:

1. Go to **EC2 → Security Groups**
2. Select `static-web-sg`
3. Click **Inbound Rules → Edit Inbound Rules**
4. Add the following:

| Type | Protocol | Port Range | Source | Description |
|---|---|---|---|---|
| SSH | TCP | 22 | Your IP | SSH access |
| HTTP | TCP | 80 | 0.0.0.0/0 | Allow HTTP |
| HTTP | TCP | 80 | ::/0 | Allow HTTP (IPv6) |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Allow HTTPS |
| HTTPS | TCP | 443 | ::/0 | Allow HTTPS (IPv6) |

---

## 8. Verify the Website

### 8.1 Test via Public IP

Open a browser and navigate to:

```
http://54.210.100.50
```

You should see your static website.

### 8.2 Test via cURL

```bash
curl -I http://54.210.100.50
```

Expected output:

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
...
```

---

## 9. Optional — Bind a Custom Domain

### 9.1 Create a DNS Record

If your domain is managed by **Route 53**:

1. Go to **Route 53 → Hosted Zones → your-domain.com**
2. Click **Create Record**
3. Set:
   - **Record name:** `www` (or leave blank for apex)
   - **Record type:** `A`
   - **Value:** `54.210.100.50` (your EC2 public IP)
   - **TTL:** 300
4. Click **Create Records**

> For the **apex domain** (e.g., `example.com`), create an A record pointing to the EC2 IP.
> For **www**, create a CNAME pointing to `example.com` or another A record with the same IP.

### 9.2 Update Nginx Server Name

Make sure your Nginx config has the correct `server_name`:

```nginx
server_name example.com www.example.com;
```

Then reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 10. Optional — Enable HTTPS with Let's Encrypt

### 10.1 Install Certbot

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### 10.2 Obtain an SSL Certificate

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot will:
1. Verify domain ownership via an HTTP challenge
2. Obtain a certificate from Let's Encrypt
3. Automatically modify your Nginx config to use HTTPS
4. Set up automatic redirection from HTTP to HTTPS

### 10.3 Verify Auto-Renewal

```bash
sudo certbot renew --dry-run
```

Let's Encrypt certificates are valid for 90 days. Certbot installs a systemd timer for auto-renewal:

```bash
sudo systemctl list-timers | grep certbot
```

### 10.4 Post-HTTPS Nginx Config

After Certbot, your config will look something like:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/static-site;
    index index.html;

    # ... rest of your config
}
```

---

## 11. Optional — Keep the Server Updated Automatically

### 11.1 Enable Unattended Upgrades

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

### 11.2 Auto-Update Strategy

Edit the configuration:

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Ensure these lines are uncommented:

```
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
    "${distro_id}ESMApps:${distro_codename}-apps-security";
    "${distro_id}ESM:${distro_codename}-infra-security";
};
```

---

## 12. Troubleshooting

### Connection Refused / Timeout

| Cause | Fix |
|---|---|
| Security group blocks port 80/443 | Add inbound rules (see Step 7) |
| Instance is stopped | Start the instance in the EC2 console |
| Nginx is not running | `sudo systemctl start nginx` |
| Wrong public IP | Verify the instance's public IPv4 address |

### 502 Bad Gateway

```bash
# Check if Nginx is running
sudo systemctl status nginx

# Check Nginx error logs
sudo tail -50 /var/log/nginx/error.log
```

### 403 Forbidden

```bash
# Check file ownership
ls -la /var/www/static-site/

# Fix ownership
sudo chown -R www-data:www-data /var/www/static-site

# Fix permissions
sudo chmod -R 755 /var/www/static-site
```

### Nginx Configuration Errors

```bash
# Test config
sudo nginx -t

# View detailed error
sudo journalctl -u nginx --no-pager -n 50
```

### Website Shows Default Nginx Page

- Ensure your files are in the correct `root` directory as defined in the Nginx config
- Ensure the default site is disabled: `sudo rm /etc/nginx/sites-enabled/default`
- Reload Nginx: `sudo systemctl reload nginx`

---

## 13. Cleaning Up / Cost Management

### Stop the Instance (When Not in Use)

```bash
# Via AWS CLI
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
```

Or in the console: **EC2 → Instances → Actions → Stop instance**

> Stopped instances still incur EBS storage charges (~$0.08/GB/month for gp3).

### Terminate the Instance (When Done)

```bash
# Via AWS CLI
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

> **Warning:** Termination is permanent. All data on the instance will be lost.

### Release Elastic IP (if allocated)

If you allocated an Elastic IP:

1. Go to **EC2 → Network & Security → Elastic IPs**
2. Select the IP → **Actions → Release Elastic IP address**

> Elastic IPs incur charges when not associated with a running instance.

---

## Quick Reference — Architecture

```
                    ┌──────────────────────┐
                    │       Internet        │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │   AWS Security Group  │
                    │   (Ports 80, 443)     │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │    EC2 Instance       │
                    │    (t2.micro)         │
                    │                      │
                    │  ┌────────────────┐  │
                    │  │  Nginx Server  │  │
                    │  │  (Port 80/443) │  │
                    │  └───────┬────────┘  │
                    │          │           │
                    │  ┌───────▼────────┐  │
                    │  │ /var/www/      │  │
                    │  │ static-site/   │  │
                    │  │                │  │
                    │  │  index.html    │  │
                    │  │  style.css     │  │
                    │  │  script.js     │  │
                    │  │  images/       │  │
                    │  └────────────────┘  │
                    └──────────────────────┘
```

## Estimated Monthly Cost

| Resource | Specification | Monthly Cost |
|---|---|---|
| EC2 Instance | t2.micro (750 hrs free tier) | $0.00 (first 12 months) |
| EBS Volume | 8 GB gp3 | ~$0.64 |
| Elastic IP | 1 IP (attached to running instance) | $0.00 |
| Data Transfer | First 100 GB/month | $0.00 |
| **Total** | | **~$0.64/month** |

> Costs after free tier: ~$8.50/month (t2.micro) + EBS + data transfer.
