# Creating an AWS RDS Database Instance — Complete Guide

A step-by-step guide for provisioning an AWS RDS instance, connecting to it, defining schemas, inserting data, and querying the database. Designed for the database layer of a static website project hosted on EC2.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Launch an RDS Instance](#2-launch-an-rds-instance)
3. [Configure Security Groups for RDS](#3-configure-security-groups-for-rds)
4. [Connect to the Database](#4-connect-to-the-database)
5. [Database Schema Design](#5-database-schema-design)
6. [Create Tables & Relationships](#6-create-tables--relationships)
7. [Insert Seed Data](#7-insert-seed-data)
8. [Query the Database](#8-query-the-database)
9. [Connect from the EC2 Web Server](#9-connect-from-the-ec2-web-server)
10. [Optional — Enable Automated Backups & Maintenance](#10-optional--enable-automated-backups--maintenance)
11. [Optional — Read Replicas for Performance](#11-optional--read-replicas-for-performance)
12. [Monitoring & Alerts](#12-monitoring--alerts)
13. [Troubleshooting](#13-troubleshooting)
14. [Cleaning Up / Cost Management](#14-cleaning-up--cost-management)

---

## 1. Prerequisites

| Requirement | Details |
|---|---|
| **AWS Account** | Active AWS account with billing enabled |
| **EC2 Instance** | Running EC2 instance in the same VPC (see the [EC2 hosting guide](../hosting-static-website-on-ec2.md)) |
| **VPC** | Default VPC or a custom VPC with public + private subnets |
| **MySQL Client** | Installed on EC2 or local machine (`mysql` CLI) |
| **Security Group** | A security group that allows MySQL/Aurora port 3306 |

---

## 2. Launch an RDS Instance

### 2.1 Navigate to RDS

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/)
2. Go to **RDS → Databases → Create database**

### 2.2 Engine Selection

| Setting | Recommendation |
|---|---|
| **Engine type** | **MySQL** |
| **Engine version** | MySQL 8.0.39 (or latest stable 8.x) |
| **Template** | **Free tier** (if eligible) or **Production** for serious workloads |

> **Why MySQL?** Most widely supported, excellent documentation, free tier available.
> Alternatives: PostgreSQL (also free tier), Aurora MySQL, Aurora PostgreSQL.

### 2.3 Settings

| Setting | Value | Notes |
|---|---|---|
| **DB instance identifier** | `static-site-db` | Logical name visible in the console |
| **Master username** | `admin` | Default; you can choose any name |
| **Master password** | `MySecureP@ssw0rd!` | Minimum 8 chars; store in AWS Secrets Manager |
| **Confirm password** | `MySecureP@ssw0rd!` | Must match |

> **Best practice:** Never hardcode passwords. Use **AWS Secrets Manager** or **Environment Variables**.

### 2.4 Instance Configuration

| Setting | Free Tier | Production |
|---|---|---|
| **Instance class** | `db.t3.micro` | `db.t3.medium` or larger |
| **vCPU** | 2 | 2+ |
| **Memory** | 1 GB | 4 GB+ |

### 2.5 Storage

| Setting | Free Tier | Production |
|---|---|---|
| **Storage type** | General Purpose SSD (`gp3`) | General Purpose SSD (`gp3`) or Provisioned IOPS |
| **Allocated storage** | 20 GB | 100 GB+ |
| **Enable storage autoscaling** | Yes (max 100 GB) | Yes (max 1000 GB+) |

### 2.6 Connectivity

| Setting | Value |
|---|---|
| **Compute resource** | Don't connect to an EC2 compute resource (connect manually) |
| **Network type** | IPv4 |
| **VPC** | Default VPC (must match your EC2 instance's VPC) |
| **DB subnet group** | Default |
| **Public access** | **No** (recommended for production) |
| **VPC security group** | Create new: `rds-db-sg` |
| **Availability Zone** | No preference |
| **Database port** | 3306 |

> **Critical:** The RDS instance must be in the **same VPC** as your EC2 instance for private connectivity.

### 2.7 Database Options

| Setting | Value |
|---|---|
| **Initial database name** | `website_db` |
| **DB parameter group** | default.mysql8.0 |
| **Option group** | default.mysql8.0 |
| **Enable automated backups** | Yes (7-day retention) |
| **Backup window** | Select a low-traffic time |
| **Enable Encryption** | Yes (AWS managed key) |
| **Enable Performance Insights** | Yes (free tier includes 7 days) |
| **Enable Enhanced Monitoring** | Yes (60-second granularity) |
| **Maintenance window** | Select a low-traffic time |
| **Enable Deletion protection** | Yes (prevents accidental deletion) |

### 2.8 Create

Click **Create database**. The instance takes **5–10 minutes** to become available.

### 2.9 Note the Endpoint

Once the DB is available:

1. Go to **RDS → Databases → static-site-db**
2. Note the **Endpoint** (e.g., `static-site-db.abcd1234.us-east-1.rds.amazonaws.com`)
3. Note the **Port** (3306)

---

## 3. Configure Security Groups for RDS

### 3.1 Create / Edit the RDS Security Group

1. Go to **EC2 → Network & Security → Security Groups**
2. Find `rds-db-sg` (created during RDS launch)
3. Click **Inbound Rules → Edit Inbound Rules**

Add:

| Type | Protocol | Port | Source | Description |
|---|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | `sg-xxxx` (EC2 security group) | Allow EC2 to reach RDS |
| MySQL/Aurora | TCP | 3306 | `Your IP/32` | Allow local dev access (optional, remove in prod) |

> **Key concept:** Instead of allowing a specific IP, reference the **EC2 instance's security group ID**. This way, any instance in that SG can reach RDS — and no one else can.

### 3.2 EC2 Security Group (Recap)

Make sure your EC2 security group (`static-web-sg`) has:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Your IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

No outbound changes needed — default allows all outbound.

---

## 4. Connect to the Database

### 4.1 Install MySQL Client on EC2

SSH into your EC2 instance and install the MySQL client:

```bash
# Ubuntu
sudo apt update -y
sudo apt install mysql-client -y

# Amazon Linux 2023
sudo dnf install mariadb105 -y
```

### 4.2 Connect from EC2

```bash
mysql -h static-site-db.abcd1234.us-east-1.rds.amazonaws.com \
      -P 3306 \
      -u admin \
      -p
```

Enter the master password when prompted. You should see:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
...
mysql>
```

### 4.3 Connect from Your Local Machine

If you set public access to **Yes** and added your IP to the security group:

```bash
mysql -h static-site-db.abcd1234.us-east-1.rds.amazonaws.com \
      -P 3306 \
      -u admin \
      -p
```

> **Security note:** For production, keep public access **No** and only connect via EC2 (SSH tunnel or direct from app server).

### 4.4 Connect via SSH Tunnel (Recommended for Local Dev)

If RDS has **no public access**, create an SSH tunnel through EC2:

```bash
# From your local machine
ssh -i ~/Downloads/my-ec2-key.pem \
    -L 3306:static-site-db.abcd1234.us-east-1.rds.amazonaws.com:3306 \
    ubuntu@54.210.100.50 -N
```

Then connect as if RDS were local:

```bash
mysql -h 127.0.0.1 -P 3306 -u admin -p
```

> **Important:** Use `127.0.0.1` (not `localhost`) — MySQL treats `localhost` as a Unix socket connection.

### 4.5 Store Connection Info in Environment Variables

On EC2, create a config file (never commit this to Git):

```bash
# ~/.env.db (DO NOT commit to version control)
export DB_HOST="static-site-db.abcd1234.us-east-1.rds.amazonaws.com"
export DB_PORT="3306"
export DB_USER="admin"
export DB_PASS="MySecureP@ssw0rd!"
export DB_NAME="website_db"
```

Load it:

```bash
source ~/.env.db
```

Connect using variables:

```bash
mysql -h "$DB_HOST" -P "$DB_PORT" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME"
```

---

## 5. Database Schema Design

### 5.1 Entity Overview

For a static website that needs a backend data layer, we define these entities:

| Entity | Purpose |
|---|---|
| **users** | Site visitors / registered users |
| **pages** | Static page metadata (title, slug, content reference) |
| **blog_posts** | Blog articles with timestamps |
| **comments** | User comments on blog posts |
| **contacts** | Contact form submissions |
| **site_settings** | Global site configuration (key-value) |
| **analytics** | Page visit tracking |

### 5.2 ER Diagram

```
users ─────────────────┐
  │                    │
  │ 1:N                │ 1:N
  ▼                    ▼
comments            blog_posts
  │                    │
  │ N:1                │ 1:N
  ▼                    ▼
blog_posts          comments

pages ────── analytics (1:N)
site_settings (standalone key-value)
contacts (standalone submissions)
```

---

## 6. Create Tables & Relationships

Run these SQL statements after connecting to the database.

### 6.1 Switch to the Database

```sql
USE website_db;
```

### 6.2 Create Tables

```sql
-- ============================================================
-- USERS TABLE
-- ============================================================
CREATE TABLE users (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    username        VARCHAR(50)   NOT NULL UNIQUE,
    email           VARCHAR(255)  NOT NULL UNIQUE,
    password_hash   VARCHAR(255)  NOT NULL,
    full_name       VARCHAR(100)  DEFAULT NULL,
    avatar_url      VARCHAR(500)  DEFAULT NULL,
    role            ENUM('visitor', 'editor', 'admin') NOT NULL DEFAULT 'visitor',
    is_active       BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_users_email (email),
    INDEX idx_users_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- PAGES TABLE
-- ============================================================
CREATE TABLE pages (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    slug            VARCHAR(100)   NOT NULL UNIQUE,
    title           VARCHAR(255)   NOT NULL,
    meta_description VARCHAR(500)  DEFAULT NULL,
    content_type    ENUM('html', 'markdown', 'text') NOT NULL DEFAULT 'html',
    is_published    BOOLEAN        NOT NULL DEFAULT TRUE,
    sort_order      INT            NOT NULL DEFAULT 0,
    created_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_pages_slug (slug),
    INDEX idx_pages_published (is_published)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- BLOG_POSTS TABLE
-- ============================================================
CREATE TABLE blog_posts (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    author_id       INT            NOT NULL,
    slug            VARCHAR(200)   NOT NULL UNIQUE,
    title           VARCHAR(255)   NOT NULL,
    excerpt         TEXT           DEFAULT NULL,
    body            LONGTEXT       NOT NULL,
    featured_image  VARCHAR(500)   DEFAULT NULL,
    category        VARCHAR(50)    DEFAULT NULL,
    tags            JSON           DEFAULT NULL,
    is_published    BOOLEAN        NOT NULL DEFAULT FALSE,
    published_at    TIMESTAMP      NULL DEFAULT NULL,
    created_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE RESTRICT,
    INDEX idx_posts_slug (slug),
    INDEX idx_posts_author (author_id),
    INDEX idx_posts_published (is_published, published_at),
    INDEX idx_posts_category (category)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- COMMENTS TABLE
-- ============================================================
CREATE TABLE comments (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    post_id         INT            NOT NULL,
    author_id       INT            DEFAULT NULL,      -- NULL for guest comments
    guest_name      VARCHAR(100)   DEFAULT NULL,
    guest_email     VARCHAR(255)   DEFAULT NULL,
    body            TEXT           NOT NULL,
    is_approved     BOOLEAN        NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (post_id)   REFERENCES blog_posts(id) ON DELETE CASCADE,
    FOREIGN KEY (author_id) REFERENCES users(id)      ON DELETE SET NULL,
    INDEX idx_comments_post (post_id),
    INDEX idx_comments_approved (is_approved)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- CONTACTS TABLE (Form Submissions)
-- ============================================================
CREATE TABLE contacts (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    name            VARCHAR(100)   NOT NULL,
    email           VARCHAR(255)   NOT NULL,
    subject         VARCHAR(255)   DEFAULT NULL,
    message         TEXT           NOT NULL,
    ip_address      VARCHAR(45)    DEFAULT NULL,
    is_resolved     BOOLEAN        NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_contacts_resolved (is_resolved),
    INDEX idx_contacts_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- SITE_SETTINGS TABLE (Key-Value Configuration)
-- ============================================================
CREATE TABLE site_settings (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    key_name        VARCHAR(100)   NOT NULL UNIQUE,
    value           TEXT           NOT NULL,
    description     VARCHAR(255)   DEFAULT NULL,
    updated_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_settings_key (key_name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- ============================================================
-- ANALYTICS TABLE (Page Visit Tracking)
-- ============================================================
CREATE TABLE analytics (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY,
    page_id         INT            DEFAULT NULL,
    page_path       VARCHAR(500)   NOT NULL,
    visitor_ip      VARCHAR(45)    DEFAULT NULL,
    referrer        VARCHAR(500)   DEFAULT NULL,
    user_agent      VARCHAR(500)   DEFAULT NULL,
    country_code    CHAR(2)        DEFAULT NULL,
    visited_at      TIMESTAMP      NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE SET NULL,
    INDEX idx_analytics_page (page_id),
    INDEX idx_analytics_path (page_path),
    INDEX idx_analytics_date (visited_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 6.3 Verify All Tables

```sql
SHOW TABLES;
```

Expected output:

```
+-----------------------+
| Tables_in_website_db  |
+-----------------------+
| analytics             |
| blog_posts            |
| comments              |
| contacts              |
| pages                 |
| site_settings         |
| users                 |
+-----------------------+
```

### 6.4 Verify Table Structures

```sql
DESCRIBE users;
DESCRIBE blog_posts;
DESCRIBE comments;
```

---

## 7. Insert Seed Data

### 7.1 Insert an Admin User

```sql
-- Password hash for: "AdminP@ss123" (use bcrypt in real applications)
-- This is a SHA-256 example; ALWAYS use bcrypt/argon2 in production
INSERT INTO users (username, email, password_hash, full_name, role)
VALUES (
    'admin',
    'admin@example.com',
    SHA2('AdminP@ss123', 256),
    'Site Administrator',
    'admin'
);
```

### 7.2 Insert an Editor User

```sql
INSERT INTO users (username, email, password_hash, full_name, role)
VALUES (
    'editor1',
    'editor@example.com',
    SHA2('EditorP@ss456', 256),
    'Content Editor',
    'editor'
);
```

### 7.3 Insert Pages

```sql
INSERT INTO pages (slug, title, meta_description, content_type, sort_order) VALUES
('home',          'Home',          'Welcome to our website',               'html', 1),
('about',         'About Us',      'Learn more about our team',             'html', 2),
('services',      'Services',      'What we offer',                         'html', 3),
('contact',       'Contact',       'Get in touch with us',                  'html', 4),
('privacy-policy','Privacy Policy','Our privacy policy and data handling',  'html', 5);
```

### 7.4 Insert Blog Posts

```sql
INSERT INTO blog_posts (author_id, slug, title, excerpt, body, category, is_published, published_at) VALUES
(
    1,
    'welcome-to-our-site',
    'Welcome to Our Site',
    'A brief introduction to what we do and why we exist.',
    '<h2>Hello, World!</h2><p>We are thrilled to launch our new website. Stay tuned for updates, articles, and more.</p><p>Our mission is to deliver quality content and exceptional service.</p>',
    'Announcements',
    TRUE,
    NOW()
),
(
    2,
    'getting-started-with-aws',
    'Getting Started with AWS',
    'A beginner-friendly guide to cloud computing with Amazon Web Services.',
    '<h2>Why AWS?</h2><p>Amazon Web Services is the leading cloud platform, offering scalable, reliable, and inexpensive infrastructure.</p><h3>Key Services</h3><ul><li>EC2 — Virtual servers</li><li>RDS — Managed databases</li><li>S3 — Object storage</li></ul>',
    'Tutorials',
    TRUE,
    NOW() - INTERVAL 3 DAY
);
```

### 7.5 Insert Comments

```sql
INSERT INTO comments (post_id, author_id, body, is_approved) VALUES
(1, 2, 'Great launch! Excited to see more content.', TRUE),
(2, NULL, 'Very helpful tutorial — thank you!', TRUE);

-- Guest comment (no author_id)
INSERT INTO comments (post_id, guest_name, guest_email, body, is_approved) VALUES
(2, 'Jane Doe', 'jane@example.com', 'Can you write about Lambda next?', FALSE);
```

### 7.6 Insert Contact Submissions

```sql
INSERT INTO contacts (name, email, subject, message) VALUES
('John Smith', 'john@example.com', 'General Inquiry', 'I would like to know more about your services.'),
('Alice Brown', 'alice@example.com', 'Collaboration', 'Interested in a partnership opportunity.');
```

### 7.7 Insert Site Settings

```sql
INSERT INTO site_settings (key_name, value, description) VALUES
('site_name',        'My Static Website',      'Displayed in the browser title bar'),
('site_description', 'A demo site on AWS EC2', 'Meta description for SEO'),
('footer_text',      'Hosted on AWS',           'Footer copyright text'),
('contact_email',    'admin@example.com',       'Public contact email address'),
('max_comments',     '50',                      'Max comments per post'),
('analytics_enabled','true',                    'Enable page visit tracking');
```

### 7.8 Insert Analytics Samples

```sql
INSERT INTO analytics (page_id, page_path, referrer, country_code) VALUES
(1, '/home',           'https://google.com',     'US'),
(2, '/about',          'https://twitter.com',    'GB'),
(3, '/services',       NULL,                     'CA'),
(NULL, '/blog/welcome-to-our-site', 'https://linkedin.com', 'IN'),
(NULL, '/blog/getting-started-with-aws', 'https://google.com', 'DE');
```

### 7.9 Verify Data

```sql
SELECT COUNT(*) AS total_users FROM users;
SELECT COUNT(*) AS total_posts  FROM blog_posts;
SELECT COUNT(*) AS total_pages  FROM pages;
SELECT COUNT(*) AS total_comments FROM comments;
SELECT COUNT(*) AS total_contacts FROM contacts;
SELECT COUNT(*) AS total_settings FROM site_settings;
SELECT COUNT(*) AS total_analytics FROM analytics;
```

---

## 8. Query the Database

### 8.1 — Users

```sql
-- All active users
SELECT id, username, email, full_name, role, created_at
FROM users
WHERE is_active = TRUE;

-- Users by role
SELECT role, COUNT(*) AS count
FROM users
GROUP BY role;

-- Find a user by email (for authentication)
SELECT id, username, password_hash, role
FROM users
WHERE email = 'admin@example.com';
```

### 8.2 — Blog Posts

```sql
-- All published posts with author info
SELECT
    bp.id,
    bp.title,
    bp.slug,
    bp.category,
    bp.published_at,
    u.username AS author
FROM blog_posts bp
JOIN users u ON bp.author_id = u.id
WHERE bp.is_published = TRUE
ORDER BY bp.published_at DESC;

-- Posts in a specific category
SELECT title, slug, published_at
FROM blog_posts
WHERE category = 'Tutorials' AND is_published = TRUE;

-- Full post with comments
SELECT
    bp.title,
    bp.body,
    bp.published_at,
    c.body AS comment_body,
    COALESCE(u.username, c.guest_name) AS commenter
FROM blog_posts bp
LEFT JOIN comments c ON bp.id = c.post_id
LEFT JOIN users u ON c.author_id = u.id
WHERE bp.slug = 'getting-started-with-aws'
  AND c.is_approved = TRUE;

-- Post count per author
SELECT u.username, COUNT(bp.id) AS post_count
FROM users u
LEFT JOIN blog_posts bp ON u.id = bp.author_id
GROUP BY u.id;
```

### 8.3 — Pages

```sql
-- All published pages (for site navigation)
SELECT slug, title, sort_order
FROM pages
WHERE is_published = TRUE
ORDER BY sort_order;

-- Single page by slug
SELECT title, content_type, meta_description
FROM pages
WHERE slug = 'about';
```

### 8.4 — Comments

```sql
-- Pending comments awaiting approval
SELECT
    c.id,
    c.body,
    COALESCE(u.username, c.guest_name) AS commenter,
    bp.title AS post_title,
    c.created_at
FROM comments c
JOIN blog_posts bp ON c.post_id = bp.id
LEFT JOIN users u ON c.author_id = u.id
WHERE c.is_approved = FALSE;

-- Approve a comment
UPDATE comments SET is_approved = TRUE WHERE id = 3;

-- Comment count per post
SELECT bp.title, COUNT(c.id) AS comment_count
FROM blog_posts bp
LEFT JOIN comments c ON bp.id = c.post_id AND c.is_approved = TRUE
GROUP BY bp.id;
```

### 8.5 — Contacts

```sql
-- Unresolved contact submissions
SELECT id, name, email, subject, created_at
FROM contacts
WHERE is_resolved = FALSE
ORDER BY created_at DESC;

-- Mark a contact as resolved
UPDATE contacts SET is_resolved = TRUE WHERE id = 1;

-- Contact submissions count by month
SELECT
    DATE_FORMAT(created_at, '%Y-%m') AS month,
    COUNT(*) AS submissions
FROM contacts
GROUP BY month
ORDER BY month DESC;
```

### 8.6 — Site Settings

```sql
-- Get a specific setting
SELECT value FROM site_settings WHERE key_name = 'site_name';

-- Get all settings
SELECT key_name, value, description FROM site_settings;

-- Update a setting
UPDATE site_settings SET value = 'My Updated Site Name' WHERE key_name = 'site_name';
```

### 8.7 — Analytics

```sql
-- Page visits in the last 7 days
SELECT page_path, COUNT(*) AS visits
FROM analytics
WHERE visited_at >= NOW() - INTERVAL 7 DAY
GROUP BY page_path
ORDER BY visits DESC;

-- Top referrers
SELECT referrer, COUNT(*) AS visits
FROM analytics
WHERE referrer IS NOT NULL
GROUP BY referrer
ORDER BY visits DESC
LIMIT 10;

-- Visits by country
SELECT country_code, COUNT(*) AS visits
FROM analytics
GROUP BY country_code
ORDER BY visits DESC;

-- Total visits today
SELECT COUNT(*) AS today_visits
FROM analytics
WHERE DATE(visited_at) = CURDATE();
```

---

## 9. Connect from the EC2 Web Server

If your static site needs a backend API to serve data from RDS, here's how to connect from a Node.js or Python app running on EC2.

### 9.1 Node.js (Express API)

**Install dependencies:**

```bash
cd /var/www/static-site
npm init -y
npm install express mysql2 dotenv cors
```

**Create `db.js` (database connection pool):**

```javascript
const mysql = require('mysql2/promise');
require('dotenv').config();

const pool = mysql.createPool({
    host:     process.env.DB_HOST,
    port:     parseInt(process.env.DB_PORT || '3306'),
    user:     process.env.DB_USER,
    password: process.env.DB_PASS,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

**Create `api.js` (sample API endpoints):**

```javascript
const express = require('express');
const cors = require('cors');
const db = require('./db');

const app = express();
app.use(cors());
app.use(express.json());

// GET all published blog posts
app.get('/api/posts', async (req, res) => {
    try {
        const [rows] = await db.execute(`
            SELECT bp.id, bp.title, bp.slug, bp.excerpt, bp.category, bp.published_at, u.username AS author
            FROM blog_posts bp
            JOIN users u ON bp.author_id = u.id
            WHERE bp.is_published = TRUE
            ORDER BY bp.published_at DESC
        `);
        res.json(rows);
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
});

// GET a single post by slug with comments
app.get('/api/posts/:slug', async (req, res) => {
    try {
        const [post] = await db.execute(`
            SELECT bp.*, u.username AS author
            FROM blog_posts bp
            JOIN users u ON bp.author_id = u.id
            WHERE bp.slug = ? AND bp.is_published = TRUE
        `, [req.params.slug]);

        if (post.length === 0) return res.status(404).json({ error: 'Post not found' });

        const [comments] = await db.execute(`
            SELECT c.id, c.body, COALESCE(u.username, c.guest_name) AS commenter, c.created_at
            FROM comments c
            LEFT JOIN users u ON c.author_id = u.id
            WHERE c.post_id = ? AND c.is_approved = TRUE
            ORDER BY c.created_at ASC
        `, [post[0].id]);

        res.json({ ...post[0], comments });
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
});

// POST a contact form submission
app.post('/api/contacts', async (req, res) => {
    try {
        const { name, email, subject, message } = req.body;
        await db.execute(`
            INSERT INTO contacts (name, email, subject, message, ip_address)
            VALUES (?, ?, ?, ?, ?)
        `, [name, email, subject, message, req.ip]);
        res.json({ success: true });
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
});

// GET site settings
app.get('/api/settings', async (req, res) {
    try {
        const [rows] = await db.execute('SELECT key_name, value FROM site_settings');
        const settings = {};
        rows.forEach(r => settings[r.key_name] = r.value);
        res.json(settings);
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
});

app.listen(3000, () => console.log('API running on port 3000'));
```

**Create `.env` on EC2:**

```bash
# /var/www/static-site/.env
DB_HOST=static-site-db.abcd1234.us-east-1.rds.amazonaws.com
DB_PORT=3306
DB_USER=admin
DB_PASS=MySecureP@ssw0rd!
DB_NAME=website_db
```

**Run the API:**

```bash
node api.js
```

### 9.2 Python (Flask API)

**Install dependencies:**

```bash
pip3 install flask mysql-connector-python python-dotenv
```

**Create `app.py`:**

```python
import os
from flask import Flask, jsonify, request
import mysql.connector
from dotenv import load_dotenv

load_dotenv()

app = Flask(__name__)

def get_db():
    return mysql.connector.connect(
        host=os.getenv('DB_HOST'),
        port=int(os.getenv('DB_PORT', 3306)),
        user=os.getenv('DB_USER'),
        password=os.getenv('DB_PASS'),
        database=os.getenv('DB_NAME')
    )

@app.route('/api/posts')
def get_posts():
    conn = get_db()
    cursor = conn.cursor(dictionary=True)
    cursor.execute("""
        SELECT bp.id, bp.title, bp.slug, bp.excerpt, bp.category, bp.published_at, u.username AS author
        FROM blog_posts bp JOIN users u ON bp.author_id = u.id
        WHERE bp.is_published = TRUE ORDER BY bp.published_at DESC
    """)
    posts = cursor.fetchall()
    cursor.close()
    conn.close()
    return jsonify(posts)

@app.route('/api/contacts', methods=['POST'])
def submit_contact():
    data = request.json
    conn = get_db()
    cursor = conn.cursor()
    cursor.execute(
        "INSERT INTO contacts (name, email, subject, message) VALUES (%s, %s, %s, %s)",
        (data['name'], data['email'], data.get('subject'), data['message'])
    )
    conn.commit()
    cursor.close()
    conn.close()
    return jsonify({'success': True})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=3000)
```

### 9.3 Update Nginx to Proxy API Requests

Add to your Nginx server block:

```nginx
# Proxy API requests to Node.js / Python backend
location /api/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_cache_bypass $http_upgrade;
}
```

Reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## 10. Optional — Enable Automated Backups & Maintenance

RDS creates automated daily backups by default (7-day retention). Increase retention for production:

```bash
aws rds modify-db-instance \
    --db-instance-identifier static-site-db \
    --backup-retention-period 30 \
    --apply-immediately
```

### Manual Snapshot

```bash
aws rds create-db-snapshot \
    --db-instance-identifier static-site-db \
    --db-snapshot-identifier static-site-db-snapshot-20260616
```

### Restore from Snapshot

```bash
aws rds restore-db-instance-from-db-snapshot \
    --db-instance-identifier static-site-db-restored \
    --db-snapshot-identifier static-site-db-snapshot-20260616
```

---

## 11. Optional — Read Replicas for Performance

Create a read replica to offload read queries:

```bash
aws rds create-db-instance-read-replica \
    --db-instance-identifier static-site-db-replica \
    --source-db-instance-identifier static-site-db
```

Connect to the replica for read-only queries:

```bash
mysql -h static-site-db-replica.xxxx.us-east-1.rds.amazonaws.com \
      -u admin -p website_db
```

> Use the **primary endpoint** for writes and the **replica endpoint** for reads.

---

## 12. Monitoring & Alerts

### 12.1 CloudWatch Metrics

Key metrics to monitor:

| Metric | Alert Threshold |
|---|---|
| `CPUUtilization` | > 80% for 5 min |
| `FreeableMemory` | < 100 MB |
| `ReadIOPS` / `WriteIOPS` | Approaching provisioned limit |
| `DatabaseConnections` | > 80% of max |
| `FreeStorageSpace` | < 5 GB |

### 12.2 Create a CloudWatch Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name "rds-high-cpu" \
    --alarm-description "RDS CPU over 80%" \
    --metric-name CPUUtilization \
    --namespace AWS/RDS \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --dimensions Name=DBInstanceIdentifier,Value=static-site-db \
    --evaluation-periods 1 \
    --alarm-actions arn:aws:sns:us-east-1:123456789012:db-alerts
```

### 12.3 Performance Insights

Access via the RDS console:
1. Go to **RDS → Databases → static-site-db**
2. Click **Performance Insights** tab
3. View top SQL queries, wait events, and load analysis

---

## 13. Troubleshooting

### Cannot Connect to RDS

| Cause | Fix |
|---|---|
| Security group blocks port 3306 | Add inbound rule from EC2 SG or your IP |
| Wrong endpoint | Verify the endpoint in the RDS console |
| RDS in different VPC than EC2 | Ensure both are in the same VPC, or set up VPC peering |
| Password mismatch | Reset the master password in RDS console |
| Instance still creating | Wait until status is "Available" |

### Reset Master Password

```bash
aws rds modify-db-instance \
    --db-instance-identifier static-site-db \
    --master-user-password NewSecureP@ss456! \
    --apply-immediately
```

### Connection Timeout

```bash
# Test connectivity from EC2
telnet static-site-db.abcd1234.us-east-1.rds.amazonaws.com 3306

# Or use nc
nc -zv static-site-db.abcd1234.us-east-1.rds.amazonaws.com 3306
```

### Slow Queries

```sql
-- Enable slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;  -- queries > 2 seconds

-- View slow queries
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;

-- Analyze a specific query
EXPLAIN ANALYZE
SELECT bp.title, COUNT(c.id) FROM blog_posts bp LEFT JOIN comments c ON bp.id = c.post_id GROUP BY bp.id;
```

---

## 14. Cleaning Up / Cost Management

### Stop the RDS Instance (Temporarily)

```bash
aws rds stop-db-instance --db-instance-identifier static-site-db
```

> RDS auto-starts after 7 days of being stopped. You cannot stop for longer without a custom solution.

### Delete the RDS Instance (Permanent)

```bash
# Create a final snapshot before deleting
aws rds delete-db-instance \
    --db-instance-identifier static-site-db \
    --skip-final-snapshot false \
    --final-db-snapshot-identifier static-site-db-final-snapshot \
    --delete-automated-backups true
```

> **Warning:** Deletion is permanent. The final snapshot preserves your data.

### Estimated Monthly Cost

| Resource | Specification | Monthly Cost |
|---|---|---|
| RDS Instance | db.t3.micro (free tier) | $0.00 (first 12 months) |
| Storage | 20 GB gp3 | ~$1.60 |
| Backup Storage | 7-day retention (~20 GB) | $0.00 (same-region free) |
| **Total (free tier)** | | **~$1.60/month** |
| **Total (post free tier)** | db.t3.micro | **~$14.60/month** |

---

## Quick Reference — Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                         AWS VPC                              │
│                                                              │
│  ┌─────────────────────┐     ┌─────────────────────────────┐│
│  │   EC2 Instance      │     │    RDS Instance             ││
│  │   (Public Subnet)   │     │    (Private Subnet)         ││
│  │                     │     │                             ││
│  │  ┌───────────────┐  │     │  ┌───────────────────────┐ ││
│  │  │    Nginx      │  │     │  │    MySQL 8.0          │ ││
│  │  │  (Port 80/443)│  │     │  │  (Port 3306)          │ ││
│  │  │       │       │  │     │  │                       │ ││
│  │  │  ┌────▼────┐  │  │     │  │  website_db           │ ││
│  │  │  │ Static  │  │  │     │  │  ├─ users             │ ││
│  │  │  │ Files   │  │  │     │  │  ├─ pages             │ ││
│  │  │  └─────────┘  │  │     │  │  ├─ blog_posts        │ ││
│  │  │  ┌─────────┐  │  │     │  │  ├─ comments          │ ││
│  │  │  │  API    │◄─┼──┼─────┼──┼──┼─ contacts          │ ││
│  │  │  │ (3000)  │  │  │     │  │  ├─ site_settings     │ ││
│  │  │  └─────────┘  │  │     │  │  └─ analytics         │ ││
│  │  └───────────────┘  │     │  └───────────────────────┘ ││
│  └─────────────────────┘     └─────────────────────────────┘│
│                                                              │
│  ┌──────────────────────────────────────────────────────────┐│
│  │              Security Groups                              ││
│  │  static-web-sg:  80, 443 (inbound from internet)        ││
│  │                   3306 (outbound to rds-db-sg)           ││
│  │  rds-db-sg:      3306 (inbound from static-web-sg)      ││
│  └──────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────┘
```

---

## SQL Quick Reference Card

```sql
-- ════════════════════════════════════════════════════════════
--  COMMON OPERATIONS
-- ════════════════════════════════════════════════════════════

-- List databases
SHOW DATABASES;

-- Switch database
USE website_db;

-- Show tables
SHOW TABLES;

-- Describe a table
DESCRIBE users;

-- Create a new database user (limited privileges)
CREATE USER 'app_user'@'%' IDENTIFIED BY 'AppUserP@ss789!';
GRANT SELECT, INSERT, UPDATE ON website_db.* TO 'app_user'@'%';
FLUSH PRIVILEGES;

-- Export database to SQL file (from EC2 terminal)
mysqldump -h "$DB_HOST" -u admin -p"$DB_PASS" website_db > backup.sql

-- Import SQL file
mysql -h "$DB_HOST" -u admin -p"$DB_PASS" website_db < backup.sql
```
