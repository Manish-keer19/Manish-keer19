# Complete MySQL Database Backup & Restore Guide (Ubuntu Linux & AWS EC2)

> **Environment Focus:** Ubuntu Server (20.04 / 22.04 / 24.04 LTS) & AWS EC2
>
> **Standard Examples Used Throughout This Guide:**
> - **Primary database:** `directorydb`
> - **Additional databases:** `karyakartadb`, `ranneetisurvey`
> - **MySQL username:** `root` (and dedicated backup user examples where safer)
> - **Backup directory:** `/home/ubuntu/mysql_backups/`
>
> **Note on Password Prompts on Ubuntu:**
> - Commands with `-p` (e.g., `mysqldump -u root -p ...`) **will prompt** for your MySQL password interactively. Never type the password right after `-p` (`-pMyPass`) in production because it stays visible in shell history (`~/.bash_history`).
> - On default Ubuntu MySQL installations where `root` uses the `auth_socket` plugin, commands prefixed with `sudo` (`sudo mysqldump ...`) **do NOT prompt** for a MySQL password (they may prompt for your Ubuntu `sudo` password).
> - Commands using `--defaults-extra-file=/home/ubuntu/.my.cnf` **do NOT prompt** for a password and are the recommended method for automated cron backups.

---

## Table of Contents

- [Prerequisites & Quick Setup](#prerequisites--quick-setup)
- [1. Basic MySQL Dump](#1-basic-mysql-dump)
- [2. Structure and Data Dumps](#2-structure-and-data-dumps)
- [3. Individual Table Backup](#3-individual-table-backup)
- [4. Complete Database Backup](#4-complete-database-backup)
- [5. Compressed Database Backup](#5-compressed-database-backup)
- [6. MySQL Restore Commands](#6-mysql-restore-commands)
- [7. Advanced Backup Scenarios](#7-advanced-backup-scenarios)
- [8. Linux Automation](#8-linux-automation)
- [9. Real-World Examples](#9-real-world-examples)
- [10. Backup Folder Structure](#10-backup-folder-structure)
- [11. Important Differences](#11-important-differences)
- [12. Common Errors and Troubleshooting](#12-common-errors-and-troubleshooting)
- [13. Best Practices](#13-best-practices)

---

## Prerequisites & Quick Setup

Before running backups, verify that `mysqldump` and `mysql` are installed on your Ubuntu EC2 server and create the base backup directory:

```bash
# Check MySQL client and mysqldump versions (no password needed)
mysqldump --version
mysql --version

# Create the organized backup directory structure (no password needed)
mkdir -p /home/ubuntu/mysql_backups/{full_database,all_databases,individual_tables,structure_only,data_only,filtered_rows,logs}

# Check available disk space before starting any backup
df -h /home/ubuntu
```

**Expected Output (example):**
```text
mysqldump  Ver 8.0.39-0ubuntu0.22.04.1 for Linux on x86_64 ((Ubuntu))
mysql  Ver 8.0.39-0ubuntu0.22.04.1 for Linux on x86_64 ((Ubuntu))
```

---

## 1. Basic MySQL Dump

`mysqldump` connects to MySQL, reads table definitions (`CREATE TABLE`) and rows (`INSERT INTO`), and writes them as plain-text SQL statements to a file using the shell redirect operator `>`.

### 1.1 Full Database Dump (Structure + Data)

Exports all tables, structure, indexes, and data from `directorydb`.

* **Prompts for MySQL password:** Yes (`-p`)

```bash
mysqldump -u root -p directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql
```

* **If Ubuntu `root` uses `auth_socket` (does NOT prompt for MySQL password):**

```bash
sudo mysqldump directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql
```

* **Parameters explained:**
  * `-u root`: Connect as MySQL user `root`.
  * `-p`: Prompt interactively for password.
  * `directorydb`: The database name to export.
  * `>`: Redirects output into the `.sql` file instead of printing to the terminal.
* **Resulting file:** `/home/ubuntu/mysql_backups/full_database/directorydb_backup.sql` (contains `DROP TABLE IF EXISTS`, `CREATE TABLE`, and `INSERT INTO` statements for every table).

### 1.2 Single Table Dump

Exports only the `users` table (structure + data) from `directorydb`.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p directorydb users > /home/ubuntu/mysql_backups/individual_tables/users.sql
```

### 1.3 Multiple Selected Tables Dump

Exports only `users`, `posts`, and `comments` from `directorydb` into **one** SQL file.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p directorydb users posts comments > /home/ubuntu/mysql_backups/individual_tables/users_posts_comments.sql
```

* **Note:** Everything after the database name (`directorydb`) is treated as a table name, separated by spaces.

### 1.4 All Tables in a Database

By default, passing only the database name exports **every table** in that database (plus views).

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_all_tables.sql
```

### 1.5 All Databases Dump

Exports **every database** on the MySQL server (`directorydb`, `karyakartadb`, `ranneetisurvey`, and system databases) into one SQL file.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --all-databases > /home/ubuntu/mysql_backups/all_databases/all_databases_backup.sql
```

* **Resulting file:** Includes `CREATE DATABASE` and `USE <db_name>;` statements automatically for every database.

### 1.6 Specific Multiple Databases Dump

Exports only `directorydb` and `karyakartadb` (leaving out `ranneetisurvey` and system databases).

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --databases directorydb karyakartadb > /home/ubuntu/mysql_backups/full_database/selected_databases.sql
```

* **Important:** When using `--databases`, `CREATE DATABASE` and `USE` statements **are included** automatically in the output file.

### 1.7 Database Dump with Custom Output Filename

Use any descriptive filename (or include date/time with `$(date +%F_%H-%M-%S)`).

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_before_migration_$(date +%F_%H-%M-%S).sql
```

* **Example resulting file:** `directorydb_before_migration_2026-12-15_14-57-41.sql`

---

## 2. Structure and Data Dumps

Sometimes you only need the table design (schema) without sensitive production rows, or only the row data to load into an already-created schema.

### 2.1 Structure Only (`--no-data` or `-d`)

Exports `CREATE TABLE`, primary keys, indexes, foreign keys, auto-increment definitions, and constraints—**zero rows**.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --no-data directorydb > /home/ubuntu/mysql_backups/structure_only/directorydb_structure.sql
```

* Short flag equivalent: `-d` (identical to `--no-data`).

### 2.2 Data Only (`--no-create-info` or `-t`)

Exports only `INSERT INTO` statements—**no** `CREATE TABLE` or `DROP TABLE` statements.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --no-create-info directorydb > /home/ubuntu/mysql_backups/data_only/directorydb_data.sql
```

* Short flag equivalent: `-t` (identical to `--no-create-info`).
* **Warning:** You can only restore a data-only dump into a database that **already has matching tables created**.

### 2.3 Structure and Data Together (Default Behavior)

Running `mysqldump` without `--no-data` or `--no-create-info` exports both structure and data.

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --single-transaction directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_full.sql
```

### 2.4 Schema-Only Backup (Including Routines, Triggers, Events)

To back up an **entire application schema** (tables + views + stored procedures + functions + triggers + events) with no row data:

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --no-data --routines --triggers --events directorydb > /home/ubuntu/mysql_backups/structure_only/directorydb_complete_schema.sql
```

### 2.5 Empty Database Structure Backup (Resetting Auto-Increment)

Useful for spinning up a clean staging/dev database with the exact same schema as production, without production data:

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --no-data --routines --triggers --events directorydb | sed 's/AUTO_INCREMENT=[0-9]*\b//' > /home/ubuntu/mysql_backups/structure_only/directorydb_empty_template.sql
```

* **How it works:** `sed` strips `AUTO_INCREMENT=45821` so new tables in dev/staging start cleanly from ID `1`.

### 2.6 Indexes, Primary Keys, Foreign Keys, and Constraints

By default, `mysqldump` **automatically includes** inside every `CREATE TABLE` statement:
- **Primary keys** (`PRIMARY KEY (id)`)
- **Unique & regular indexes** (`UNIQUE KEY`, `KEY idx_email (email)`)
- **Foreign keys & constraints** (`CONSTRAINT fk_... FOREIGN KEY (...) REFERENCES ... ON DELETE CASCADE`)
- **Check constraints & default values**

To verify constraints are present inside your dump file (no password needed):

```bash
grep -E "PRIMARY KEY|UNIQUE KEY|FOREIGN KEY|CONSTRAINT" /home/ubuntu/mysql_backups/structure_only/directorydb_structure.sql | head -n 30
```

---

## 3. Individual Table Backup

Table-level backups are ideal before running risky `UPDATE`/`DELETE` queries or migrating a single table between servers.

### 3.1 One Table — Structure and Data

```bash
# Prompts for password
mysqldump -u root -p --single-transaction directorydb users > /home/ubuntu/mysql_backups/individual_tables/users.sql
```

### 3.2 One Table — Structure Only

```bash
# Prompts for password
mysqldump -u root -p --no-data directorydb users > /home/ubuntu/mysql_backups/structure_only/users_structure.sql
```

### 3.3 One Table — Data Only

```bash
# Prompts for password
mysqldump -u root -p --no-create-info directorydb users > /home/ubuntu/mysql_backups/data_only/users_data.sql
```

### 3.4 Multiple Tables Into One File

```bash
# Prompts for password
mysqldump -u root -p --single-transaction directorydb users posts comments > /home/ubuntu/mysql_backups/individual_tables/core_tables.sql
```

### 3.5 Export Every Table Into a Separate `.sql` File (Single Terminal Command)

This **single Linux command** lists every table in `directorydb` and exports each table (structure + data) into its own `<table_name>.sql` file inside `/home/ubuntu/mysql_backups/individual_tables/directorydb/`:

* **Using `~/.my.cnf` (Recommended — does NOT prompt for password for every table!):**

```bash
mkdir -p /home/ubuntu/mysql_backups/individual_tables/directorydb && for tbl in $(mysql --defaults-extra-file=/home/ubuntu/.my.cnf -N -e "SHOW TABLES FROM directorydb;"); do mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf --single-transaction --quick directorydb "$tbl" > "/home/ubuntu/mysql_backups/individual_tables/directorydb/${tbl}.sql"; echo "Exported: ${tbl}.sql"; done
```

* **Using Ubuntu `sudo` (`auth_socket` — no MySQL password prompt):**

```bash
mkdir -p /home/ubuntu/mysql_backups/individual_tables/directorydb && for tbl in $(sudo mysql -N -e "SHOW TABLES FROM directorydb;"); do sudo mysqldump --single-transaction --quick directorydb "$tbl" > "/home/ubuntu/mysql_backups/individual_tables/directorydb/${tbl}.sql"; echo "Exported: ${tbl}.sql"; done
```

* **How it works:**
  * `mysql -N -e "SHOW TABLES FROM directorydb;"`: Prints raw table names (`-N` skips column headers).
  * `for tbl in ...; do ... done`: Loops through each table and writes `${tbl}.sql`.
* **Expected output:**
```text
Exported: comments.sql
Exported: posts.sql
Exported: users.sql
```

### 3.6 Export Selected Rows Using `--where`

Exports only rows matching a SQL `WHERE` condition (great for extracting a single tenant, active records, or debugging production bugs).

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p --single-transaction --where="status='active'" directorydb users > /home/ubuntu/mysql_backups/filtered_rows/active_users.sql
```

### 3.7 Export Records Based on Date Ranges

```bash
# Prompts for MySQL password
mysqldump -u root -p --single-transaction --where="created_at >= '2026-01-01 00:00:00' AND created_at < '2026-12-31 23:59:59'" directorydb posts > /home/ubuntu/mysql_backups/filtered_rows/posts_2026.sql
```

* **Tip:** If you want to append these rows into an existing table without dropping it first, add `--no-create-info`.

### 3.8 Export Records Based on IDs

```bash
# Export a range of IDs (prompts for password)
mysqldump -u root -p --single-transaction --where="id BETWEEN 100 AND 500" directorydb users > /home/ubuntu/mysql_backups/filtered_rows/users_100_to_500.sql

# Export specific IDs (prompts for password)
mysqldump -u root -p --single-transaction --where="id IN (1, 5, 12, 42)" directorydb users > /home/ubuntu/mysql_backups/filtered_rows/users_selected_ids.sql
```

---

## 4. Complete Database Backup

For **production** databases, never run a bare `mysqldump db > db.sql`. Always combine the proper safety and completeness flags.

### 4.1 Key `mysqldump` Flags Explained

| Flag | What It Does | Why You Need It |
| :--- | :--- | :--- |
| `--single-transaction` | Takes a consistent snapshot of **InnoDB** tables without locking reads/writes | Prevents production downtime during backup |
| `--quick` | Streams rows directly to output instead of buffering the whole table in RAM | Prevents out-of-memory crashes on large tables |
| `--routines` (`-R`) | Includes stored procedures and stored functions | Omitted by default! Essential if your app uses them |
| `--triggers` | Includes table triggers | Included by default, explicitly stating makes intent clear |
| `--events` (`-E`) | Includes MySQL Event Scheduler jobs | Omitted by default! |
| `--add-drop-table` | Adds `DROP TABLE IF EXISTS` before each `CREATE TABLE` | Included by default; ensures clean overwrite on restore |
| `--databases` (`-B`) | Treats all listed names as databases; adds `CREATE DATABASE` + `USE` | Needed when backing up 2+ specific databases |
| `--all-databases` (`-A`) | Exports every database on the MySQL instance | Full server migration or disaster recovery |
| `--set-gtid-purged=OFF` | Omits GTID metadata | Prevents restore errors when moving between RDS/EC2 servers |
| `--hex-blob` | Encodes binary/BLOB columns safely as hex | Prevents corruption of binary columns |

### 4.2 Complete Single Database Backup (`directorydb`)

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p \
  --single-transaction \
  --quick \
  --routines \
  --triggers \
  --events \
  --add-drop-table \
  --hex-blob \
  directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_complete_$(date +%F).sql
```

### 4.3 Complete Selected Databases Backup (`directorydb`, `karyakartadb`, `ranneetisurvey`)

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p \
  --single-transaction \
  --quick \
  --routines \
  --triggers \
  --events \
  --databases directorydb karyakartadb ranneetisurvey > /home/ubuntu/mysql_backups/full_database/app_databases_$(date +%F).sql
```

### 4.4 Complete All Databases Backup (Full MySQL Server)

* **Prompts for MySQL password:** Yes

```bash
mysqldump -u root -p \
  --single-transaction \
  --quick \
  --routines \
  --triggers \
  --events \
  --all-databases > /home/ubuntu/mysql_backups/all_databases/all_databases_complete_$(date +%F).sql
```

> [!WARNING]
> Restoring an `--all-databases` dump overwrites the `mysql` system database (users, passwords, permissions) as well. Be careful when restoring it onto a server with a different MySQL version or different user accounts.

---

## 5. Compressed Database Backup

Plain `.sql` backups are pure text and typically shrink by **75% to 90%** when compressed with `gzip`—saving disk space on EC2 and upload time to AWS S3.

### 5.1 Plain `.sql` vs. Compressed `.sql.gz` Using `gzip`

* **Plain `.sql` (prompts for password):**

```bash
mysqldump -u root -p --single-transaction --quick directorydb > /home/ubuntu/mysql_backups/full_database/directorydb.sql
```

* **Compressed `.sql.gz` (prompts for password):**
  Pipes `mysqldump` output directly into `gzip` in memory—**never writes an uncompressed `.sql` file to disk**.

```bash
mysqldump -u root -p --single-transaction --quick --routines --triggers --events directorydb | gzip -9 > /home/ubuntu/mysql_backups/full_database/directorydb_$(date +%F_%H-%M-%S).sql.gz
```

* **`gzip` vs. `gzip -9`:** Default `gzip` (level 6) is very fast and shrinks ~80%. `gzip -9` shrinks slightly more (~85%) but uses more CPU. For huge EC2 backups, default `gzip` is usually the sweet spot.

### 5.2 Restore a Compressed `.sql.gz` Backup

* **Prompts for MySQL password:** Yes

```bash
gunzip < /home/ubuntu/mysql_backups/full_database/directorydb_2026-12-15_14-57-41.sql.gz | mysql -u root -p directorydb
```

* Alternative using `zcat`:

```bash
zcat /home/ubuntu/mysql_backups/full_database/directorydb_2026-12-15_14-57-41.sql.gz | mysql -u root -p directorydb
```

### 5.3 Automatic Backup Folder Creation + Timestamped Filename

One copy-paste command that creates today's folder automatically and saves a compressed timestamped backup:

* **Prompts for MySQL password:** Yes

```bash
BACKUP_DIR="/home/ubuntu/mysql_backups/daily/$(date +%F)"
mkdir -p "$BACKUP_DIR"
mysqldump -u root -p --single-transaction --quick --routines --triggers --events directorydb | gzip > "$BACKUP_DIR/directorydb_$(date +%F_%H-%M-%S).sql.gz"
ls -lh "$BACKUP_DIR"
```

### 5.4 Backing Up Large Databases Efficiently (Multi-Core Compression & Zero-RAM Buffering)

For databases **larger than 5 GB**:
1. Always use `--single-transaction --quick` (streams row-by-row, minimal RAM).
2. Install `pigz` (parallel `gzip` using all CPU cores) for 3x–6x faster compression:

```bash
# Install pigz once on Ubuntu (no MySQL password needed)
sudo apt update && sudo apt install -y pigz

# Backup using all CPU cores (prompts for MySQL password)
mysqldump -u root -p --single-transaction --quick --routines --triggers --events directorydb | pigz > /home/ubuntu/mysql_backups/full_database/directorydb_large_$(date +%F).sql.gz
```

---
## 6. MySQL Restore Commands

> [!CAUTION]
> **DESTRUCTIVE OPERATION WARNING:** Restoring a SQL dump containing `DROP TABLE IF EXISTS` **permanently deletes existing data** in those tables before inserting the backup rows. Always verify which database you are restoring into and take a safety backup of the current database before overwriting it!

### 6.1 Difference Between `mysqldump` and `mysql` Commands

| Command | Direction | Purpose | Typical Shell Operator |
| :--- | :--- | :--- | :--- |
| **`mysqldump`** | **Database → File** | Reads data/structure from MySQL and exports SQL statements | `>` (write to file) |
| **`mysql`** | **File → Database** | Connects to MySQL and executes SQL statements from a file or stdin | `<` (read from file) |

### 6.2 Create a Database Before Restoring

If a single-database backup was created **without** `--databases` or `--all-databases`, you must create the empty target database first:

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS directorydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### 6.3 Restore a Complete Single Database

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p directorydb < /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql
```

### 6.4 Restore All Databases

No database name is passed because `--all-databases` dumps include `CREATE DATABASE` and `USE` statements internally.

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p < /home/ubuntu/mysql_backups/all_databases/all_databases_backup.sql
```

### 6.5 Restore a Single Table

Restores only `users.sql` into `directorydb` (leaves all other tables untouched).

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p directorydb < /home/ubuntu/mysql_backups/individual_tables/users.sql
```

### 6.6 Restore Multiple Tables

* **From one combined file (`users_posts_comments.sql`):**

```bash
mysql -u root -p directorydb < /home/ubuntu/mysql_backups/individual_tables/users_posts_comments.sql
```

* **From separate `.sql` files in a folder (using `~/.my.cnf` — no password prompt):**

```bash
for file in /home/ubuntu/mysql_backups/individual_tables/directorydb/*.sql; do
  echo "Restoring: $file"
  mysql --defaults-extra-file=/home/ubuntu/.my.cnf directorydb < "$file"
done
```

### 6.7 Restore Structure Only

Creates empty tables, indexes, and constraints inside `directorydb`:

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p directorydb < /home/ubuntu/mysql_backups/structure_only/directorydb_structure.sql
```

### 6.8 Restore Data Only

Loads row data into **already-existing** tables in `directorydb`:

* **Prompts for MySQL password:** Yes

```bash
mysql -u root -p directorydb < /home/ubuntu/mysql_backups/data_only/directorydb_data.sql
```

### 6.9 Restore Compressed `.sql.gz` Files

* **Single database (prompts for password):**

```bash
gunzip < /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql.gz | mysql -u root -p directorydb
```

* **All databases (prompts for password):**

```bash
gunzip < /home/ubuntu/mysql_backups/all_databases/all_databases_backup.sql.gz | mysql -u root -p
```

### 6.10 Restore Into a Different Database Name

To clone `directorydb` into a new database called `directorydb_staging` (only works cleanly if the dump did **NOT** use `--databases`):

* **Prompts for MySQL password:** Yes

```bash
# 1. Create the new target database
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS directorydb_staging CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 2. Import the directorydb backup into directorydb_staging
mysql -u root -p directorydb_staging < /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql
```

### 6.11 Import SQL Files From Inside the MySQL Shell (`source`)

Useful when you are already logged into MySQL interactively and want to see progress line-by-line:

```sql
USE directorydb;
SOURCE /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql;
```

---

## 7. Advanced Backup Scenarios

### 7.1 Backup Without Locking InnoDB Tables (Consistent Snapshot)

In production, users read and write to your database 24/7. `--single-transaction` starts a transaction snapshot so **InnoDB tables are NEVER locked**:

```bash
mysqldump -u root -p --single-transaction --quick directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_consistent.sql
```

* **Note for mixed MyISAM + InnoDB tables:** `--single-transaction` only applies to InnoDB. If your DB still uses legacy MyISAM tables, they require `--lock-tables` for consistency.

### 7.2 Backup Excluding Selected Tables (`--ignore-table`)

Skip huge temporary, log, or cache tables (e.g., `audit_logs`, `sessions`). You **must** prefix every table with `dbname.tablename` and repeat `--ignore-table` for each one:

```bash
mysqldump -u root -p --single-transaction --quick \
  --ignore-table=directorydb.audit_logs \
  --ignore-table=directorydb.sessions \
  directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_no_logs.sql
```

### 7.3 Backup Without `CREATE DATABASE` Statements

Do **not** pass `--databases` or `--all-databases` (or add `--no-create-db` / `-n` when using `--databases`):

```bash
mysqldump -u root -p --single-transaction --no-create-db directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_no_createdb.sql
```

### 7.4 Backup Without `DROP TABLE` Statements

Use `--skip-add-drop-table` if you never want a restore to accidentally drop existing tables:

```bash
mysqldump -u root -p --single-transaction --skip-add-drop-table directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_no_drop.sql
```

### 7.5 Backup Using a Specific Dedicated MySQL Backup User

Using `root` for backups violates least privilege. Create a read-only backup user inside MySQL:

```sql
CREATE USER 'backup_user'@'localhost' IDENTIFIED BY 'ChangeThisStrongPassword!';
GRANT SELECT, SHOW VIEW, TRIGGER, LOCK TABLES, RELOAD, PROCESS, EVENT ON *.* TO 'backup_user'@'localhost';
FLUSH PRIVILEGES;
```

Run dump as `backup_user` (prompts for password):

```bash
mysqldump -u backup_user -p --single-transaction --quick --no-tablespaces directorydb > /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql
```

### 7.6 Backup a Remote MySQL Server & Custom Port (e.g., AWS RDS or Another EC2)

Use `-h` (hostname/IP) and `-P` (capital `P` for port; lowercase `-p` is password!):

```bash
mysqldump -h 10.0.1.25 -P 3307 -u root -p \
  --single-transaction \
  --quick \
  --set-gtid-purged=OFF \
  directorydb | gzip > /home/ubuntu/mysql_backups/full_database/remote_directorydb_$(date +%F).sql.gz
```

* **AWS RDS tip:** `--set-gtid-purged=OFF` and `--column-statistics=0` (if dumping from MySQL 8 client to MySQL 5.7 server) prevent common RDS export errors.

### 7.7 Safer Password Handling Using `~/.my.cnf` (Recommended for Automation)

Instead of passing passwords in commands (which exposes them in `ps aux` and `~/.bash_history`), store credentials in a restricted configuration file:

1. Create `/home/ubuntu/.my.cnf`:

```ini
[client]
user=root
password=YOUR_ACTUAL_MYSQL_PASSWORD
host=127.0.0.1
port=3306
```

2. Lock down permissions so **only `ubuntu`** can read it:

```bash
chmod 600 /home/ubuntu/.my.cnf
```

3. Now run `mysqldump` or `mysql` **without any password prompt and zero password exposure**:

```bash
mysqldump --defaults-extra-file=/home/ubuntu/.my.cnf --single-transaction --quick directorydb | gzip > /home/ubuntu/mysql_backups/full_database/directorydb_$(date +%F).sql.gz
```

---

## 8. Linux Automation

### 8.1 Create Backup Directories

```bash
mkdir -p /home/ubuntu/mysql_backups/{full_database,all_databases,individual_tables,structure_only,data_only,filtered_rows,logs}
```

### 8.2 Complete Automated Daily Backup Script (`backup_mysql.sh`)

Create `/home/ubuntu/scripts/backup_mysql.sh`:

```bash
#!/bin/bash
set -euo pipefail

# Configuration
MYSQL_CNF="/home/ubuntu/.my.cnf"
BACKUP_ROOT="/home/ubuntu/mysql_backups"
TIMESTAMP="$(date +%F_%H-%M-%S)"
RETENTION_DAYS=7
LOG_FILE="$BACKUP_ROOT/logs/backup_$(date +%F).log"

# Databases to back up separately
DATABASES=("directorydb" "karyakartadb" "ranneetisurvey")

# Ensure directories exist
mkdir -p "$BACKUP_ROOT"/{full_database,all_databases,individual_tables,logs}

echo "[$TIMESTAMP] Starting MySQL backups..." >> "$LOG_FILE"

# 1. Back up ALL databases into one compressed file
mysqldump --defaults-extra-file="$MYSQL_CNF" \
  --single-transaction --quick --routines --triggers --events --all-databases \
  | gzip > "$BACKUP_ROOT/all_databases/all_databases_${TIMESTAMP}.sql.gz"
echo "[$TIMESTAMP] Completed all_databases backup." >> "$LOG_FILE"

# 2. Back up EACH selected database separately
for DB in "${DATABASES[@]}"; do
  mysqldump --defaults-extra-file="$MYSQL_CNF" \
    --single-transaction --quick --routines --triggers --events "$DB" \
    | gzip > "$BACKUP_ROOT/full_database/${DB}_${TIMESTAMP}.sql.gz"
  echo "[$TIMESTAMP] Completed $DB backup." >> "$LOG_FILE"
done

# 3. Back up EACH table of directorydb separately
TABLE_DIR="$BACKUP_ROOT/individual_tables/directorydb_${TIMESTAMP}"
mkdir -p "$TABLE_DIR"
for TBL in $(mysql --defaults-extra-file="$MYSQL_CNF" -N -e "SHOW TABLES FROM directorydb;"); do
  mysqldump --defaults-extra-file="$MYSQL_CNF" --single-transaction --quick directorydb "$TBL" \
    | gzip > "$TABLE_DIR/${TBL}.sql.gz"
done
echo "[$TIMESTAMP] Completed individual table backups for directorydb." >> "$LOG_FILE"

# 4. Delete backups older than RETENTION_DAYS
find "$BACKUP_ROOT/all_databases" -type f -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete
find "$BACKUP_ROOT/full_database" -type f -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete
find "$BACKUP_ROOT/individual_tables" -mindepth 1 -maxdepth 1 -type d -mtime +$RETENTION_DAYS -exec rm -rf {} +
find "$BACKUP_ROOT/logs" -type f -name "*.log" -mtime +30 -delete

echo "[$TIMESTAMP] Cleanup complete. Backup job finished successfully." >> "$LOG_FILE"
```

Make it executable and test it manually (does **NOT** prompt for password because it uses `~/.my.cnf`):

```bash
mkdir -p /home/ubuntu/scripts
chmod +x /home/ubuntu/scripts/backup_mysql.sh
/home/ubuntu/scripts/backup_mysql.sh
```

### 8.3 Schedule Automatic Backups Using `cron`

Open the crontab editor:

```bash
crontab -e
```

Add this line to run every night at **02:30 AM** server time:

```cron
30 2 * * * /home/ubuntu/scripts/backup_mysql.sh
```

Verify the cron job is registered:

```bash
crontab -l
```

### 8.4 List, Check File Sizes, Delete Old Backups & Verify Integrity

```bash
# List all generated backups sorted newest first with human-readable sizes
find /home/ubuntu/mysql_backups -type f \( -name "*.sql" -o -name "*.sql.gz" \) -exec ls -lh {} +

# Total disk space used by all backups
du -sh /home/ubuntu/mysql_backups/*

# Verify a compressed .sql.gz file is not corrupted (silent = OK!)
gzip -t /home/ubuntu/mysql_backups/full_database/directorydb_2026-12-15_02-30-00.sql.gz && echo "BACKUP OK"

# Check the last 5 lines of a dump file (should end with "-- Dump completed on ...")
zcat /home/ubuntu/mysql_backups/full_database/directorydb_2026-12-15_02-30-00.sql.gz | tail -n 5

# Manually delete .sql.gz backups older than 14 days (dry run FIRST without -delete!)
find /home/ubuntu/mysql_backups/full_database -type f -name "*.sql.gz" -mtime +14 -print
# Run with -delete once you verify the list:
find /home/ubuntu/mysql_backups/full_database -type f -name "*.sql.gz" -mtime +14 -delete
```

**Expected end of a valid SQL dump:**
```sql
-- Dump completed on 2026-12-15  2:30:14
```

---

## 9. Real-World Examples

Copy-paste-ready commands tailored to `directorydb`, `karyakartadb`, and `ranneetisurvey` on Ubuntu/EC2:

### Example 1: Quick Pre-Deployment Backup of `directorydb`
```bash
# Prompts for MySQL password
mysqldump -u root -p --single-transaction --quick --routines --triggers --events directorydb | gzip > /home/ubuntu/mysql_backups/full_database/directorydb_pre_deploy_$(date +%F_%H-%M).sql.gz
```

### Example 2: Back Up `karyakartadb` and `ranneetisurvey` Together
```bash
# Prompts for MySQL password
mysqldump -u root -p --single-transaction --quick --routines --triggers --events --databases karyakartadb ranneetisurvey | gzip > /home/ubuntu/mysql_backups/full_database/karyakarta_and_ranneeti_$(date +%F).sql.gz
```

### Example 3: Full Server Backup Before Upgrading Ubuntu or MySQL
```bash
# Prompts for MySQL password
mysqldump -u root -p --single-transaction --quick --routines --triggers --events --all-databases | gzip > /home/ubuntu/mysql_backups/all_databases/full_server_pre_upgrade_$(date +%F).sql.gz
```

### Example 4: Export Only Schema of `ranneetisurvey` for a New Developer
```bash
# Prompts for MySQL password (safe to share — contains NO real survey responses!)
mysqldump -u root -p --no-data --routines --triggers --events ranneetisurvey > /home/ubuntu/mysql_backups/structure_only/ranneetisurvey_schema.sql
```

### Example 5: Restore `karyakartadb` From Compressed Backup Into a Fresh Database
```bash
# Prompts for MySQL password twice (once to create DB, once to restore)
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS karyakartadb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
gunzip < /home/ubuntu/mysql_backups/full_database/karyakartadb_2026-12-15_02-30-00.sql.gz | mysql -u root -p karyakartadb
```

---
## 10. Backup Folder Structure

Organizing backups into clear folders prevents accidentally restoring the wrong file during an outage.

```text
/home/ubuntu/mysql_backups/
├── full_database/
│   ├── directorydb_backup.sql
│   ├── directorydb_2026-12-15_02-30-00.sql.gz
│   ├── karyakartadb_2026-12-15_02-30-00.sql.gz
│   └── ranneetisurvey_2026-12-15_02-30-00.sql.gz
├── all_databases/
│   └── all_databases_backup.sql.gz
├── individual_tables/
│   └── directorydb/
│       ├── users.sql
│       ├── posts.sql
│       └── comments.sql
├── structure_only/
│   ├── directorydb_structure.sql
│   └── ranneetisurvey_schema.sql
├── data_only/
│   └── directorydb_data.sql
├── filtered_rows/
│   ├── active_users.sql
│   └── posts_2026.sql
└── logs/
    └── backup_2026-12-15.log
```

---

## 11. Important Differences

| Comparison | Option A | Option B | When to Use Each |
| :--- | :--- | :--- | :--- |
| **Database Dump vs. Table Dump** | **Database dump:** Exports every table, view, and (optionally) routines/triggers/events | **Table dump:** Exports only specified table(s) | Database dump for full recovery/migration; table dump before risky edits on one table |
| **Structure-Only vs. Data-Only** | **Structure-only (`--no-data`):** `CREATE TABLE`, indexes, FKs; no rows | **Data-only (`--no-create-info`):** `INSERT INTO` rows only; no `CREATE TABLE` | Structure-only for dev/staging setup or version control; data-only to seed an existing schema |
| **Full Backup vs. Partial Backup** | **Full backup:** Entire DB or server | **Partial backup:** Selected tables, `--where` rows, or `--ignore-table` | Full for disaster recovery; partial for debugging, tenant export, or skipping huge logs |
| **`.sql` vs. `.sql.gz`** | **Plain `.sql`:** Human-readable, fast to inspect, large on disk | **Compressed `.sql.gz`:** 75%–90% smaller, saves EBS/S3 storage & upload time | Plain `.sql` for tiny/temporary dumps; `.sql.gz` for all daily & production backups |
| **Single DB vs. All DBs** | **Single DB:** Portable, can be restored under a different DB name | **All DBs (`--all-databases`):** Includes system `mysql` users/permissions | Single DB for app migrations; All DBs for full EC2 server disaster recovery |
| **One SQL File vs. Separate SQL Files** | **One `.sql` file:** Fast, easy to store & restore in one command | **Separate `.sql` files:** Slower to dump, easy to restore **one** table without touching others | One file for full backups; separate files for granular table recovery |
| **Backup vs. Restore** | **Backup (`mysqldump`):** Safe, read-only export (`DB -> File`) | **Restore (`mysql`):** Destructive write/import (`File -> DB`) | Back up frequently; restore carefully after verifying target DB |

---

## 12. Common Errors and Troubleshooting

### 12.1 `ERROR 1045 (28000): Access denied for user 'root'@'localhost'`
* **Cause:** Wrong password, or Ubuntu MySQL `root` uses the `auth_socket` plugin instead of password auth.
* **Fix:**
  * Try `sudo mysqldump directorydb > backup.sql` (uses `auth_socket`).
  * Or verify credentials in `/home/ubuntu/.my.cnf` and ensure no extra spaces around `=`.

### 12.2 `ERROR 1049 (42000): Unknown database 'directorydb'`
* **Cause:** Typo in database name, or the target database hasn't been created yet before restoring.
* **Fix:**
  * Check existing DBs: `mysql -u root -p -e "SHOW DATABASES;"`
  * Create it before restoring: `mysql -u root -p -e "CREATE DATABASE directorydb;"`

### 12.3 `mysqldump: command not found`
* **Cause:** MySQL client utilities aren't installed on the EC2 server.
* **Fix (Ubuntu):**
  ```bash
  sudo apt update && sudo apt install -y mysql-client
  ```

### 12.4 `Permission denied` Writing Output File
* **Cause:** The target directory doesn't exist or is owned by `root` while you are running as `ubuntu`.
* **Fix:**
  ```bash
  mkdir -p /home/ubuntu/mysql_backups/full_database
  sudo chown -R ubuntu:ubuntu /home/ubuntu/mysql_backups
  ```

### 12.5 Disk Space Full (`No space left on device` / `gzip: stdout: No space left`)
* **Cause:** Large uncompressed `.sql` files filled up the EC2 EBS volume.
* **Fix:**
  * Check space: `df -h` and `du -sh /home/ubuntu/mysql_backups/*`.
  * Delete old backups, always pipe directly to `gzip` (never save raw `.sql`), or expand the EBS volume and run `growpart` + `resize2fs`.

### 12.6 `ERROR 2002 (HY000): Can't connect to local MySQL server` / Connection Refused
* **Cause:** MySQL service is stopped, or wrong host/port for remote server.
* **Fix:**
  ```bash
  sudo systemctl status mysql
  sudo systemctl start mysql
  ```
  For remote/RDS servers, verify EC2 Security Group allows outbound TCP `3306` and RDS Security Group allows inbound `3306` from your EC2's IP.

### 12.7 Foreign Key Constraint Errors During Restoration
* **Cause:** Restoring tables in alphabetical order when table `comments` references `users` which hasn't been created yet (or restoring data-only dumps out of order).
* **Fix:** Temporarily disable foreign key checks during the restore session:
  ```bash
  (echo "SET FOREIGN_KEY_CHECKS=0;"; cat /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql; echo "SET FOREIGN_KEY_CHECKS=1;") | mysql -u root -p directorydb
  ```
  For `.sql.gz`:
  ```bash
  (echo "SET FOREIGN_KEY_CHECKS=0;"; gunzip < /home/ubuntu/mysql_backups/full_database/directorydb_backup.sql.gz; echo "SET FOREIGN_KEY_CHECKS=1;") | mysql -u root -p directorydb
  ```

### 12.8 Incomplete or Corrupted SQL Backup
* **Cause:** Dump ran out of disk space, SSH session disconnected mid-dump, or wrong password produced an empty `0 byte` file.
* **Fix:**
  * Always check file size: `ls -lh` (a few bytes means it failed!).
  * Test `.sql.gz`: `gzip -t file.sql.gz`.
  * Confirm the final line says `-- Dump completed on ...`.
  * Use `set -euo pipefail` in bash scripts (as shown in Section 8.2) so piped errors fail loudly.

### 12.9 MySQL Version Compatibility Issues (MySQL 8.0 ↔ 5.7)
* **Cause:** `mysqldump` 8.0 uses `utf8mb4_0900_ai_ci` collation and `COLUMN_STATISTICS` which MySQL 5.7 doesn't recognize.
* **Fix:**
  * Dump with `--column-statistics=0 --set-gtid-purged=OFF` when targeting MySQL 5.7.
  * Replace unsupported collation if restoring 8.0 → 5.7:
    `sed -i 's/utf8mb4_0900_ai_ci/utf8mb4_unicode_ci/g' backup.sql`

### 12.10 Large Database Export Problems (Timeouts / OOM / Slow Restore)
* **Cause:** Buffering giant tables in RAM or single-threaded `gzip`.
* **Fix:**
  * Always use `--single-transaction --quick`.
  * Use `pigz` for parallel compression.
  * Run long dumps inside `tmux` or `screen` so an SSH drop never kills the backup mid-way.
  * For multi-100 GB databases, consider physical hot backups (**Percona XtraBackup**) or **AWS EBS/RDS Snapshots** instead of logical `mysqldump`.

---

## 13. Best Practices

1. **Production Database Backup Recommendations:**
   * Always pass `--single-transaction --quick --routines --triggers --events` for InnoDB databases.
   * Always compress with `gzip` (or `pigz` for large DBs).
   * Exclude disposable cache/session logs if they double backup size without business value.
2. **AWS EC2 Server Backup Practices:**
   * Never store backups **only** on the same EC2 EBS volume as MySQL. If the EC2 instance or volume dies, your backups die with it!
   * Sync backups off-server to **AWS S3** immediately after creation:
     ```bash
     aws s3 cp /home/ubuntu/mysql_backups/full_database/ s3://my-mysql-backups-bucket/ec2-prod/ --recursive --exclude "*" --include "*.sql.gz"
     ```
   * Pair logical `mysqldump` backups with **AWS EBS Snapshots** or **AWS RDS Automated Backups**.
3. **Password Security:**
   * Never run `mysqldump -u root -pMySecretPass` in terminal or cron (visible in `ps aux` and `~/.bash_history`).
   * Use `~/.my.cnf` with `chmod 600` and a dedicated least-privilege `backup_user`.
4. **Backup Verification & Restore Drills:**
   * Check `gzip -t` and `-- Dump completed on` automatically after every dump.
   * Once a month, restore a real backup into a temporary scratch database (`directorydb_test_restore`), check row counts, and drop the scratch database.
5. **Retention Policy (3-2-1 Rule):**
   * Keep **7 days** of daily backups locally on EC2.
   * Keep **30 days** of daily backups + **12 months** of monthly backups in **AWS S3** (using S3 Lifecycle Rules to move older backups to **S3 Glacier**).
6. **Safe Restoration Warnings:**
   * **ALWAYS** double-check the target database name before pressing `Enter` on `mysql < backup.sql`.
   * **ALWAYS** take a fresh safety dump of the *current* database right before overwriting it—even if you think it's broken.
   * Restore into a **staging/temporary database first**, verify data integrity, and only then swap or restore into production.
