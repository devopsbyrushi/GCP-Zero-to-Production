# Lecture 05 – MySQL 8.0 Installation and Database Administration

**Course:** GCP Zero to Production  
**Trainer:** Rushi – Lead DevOps & Cloud  
**Training:** RushiInfotech

## 1. What is MySQL?

MySQL is an open-source relational database management system used to store, manage and retrieve application data.

**Real-time example:** In our Flipkart training example, a database stores product, customer and order information.

```mermaid
flowchart LR
    A[Flipkart application] --> B[MySQL 8.0 on Ubuntu VM]
    B --> C[Products table]
    B --> D[Customers table]
    B --> E[Orders table]
```

## 2. Our lab configuration

| Parameter | Generic term | Example used in our lecture |
|---|---|---|
| VM name | `VM_NAME` | `mysql-server` |
| Operating system | OS | Ubuntu 24.04 LTS |
| Machine type | `MACHINE_TYPE` | `e2-medium` |
| Database | `DATABASE_NAME` | `flipkart` |
| Table | `TABLE_NAME` | `products` |
| Application user | `USERNAME` | `flipkartuser` |
| Read-only user | `USERNAME` | `readonlyuser` |
| Backup file | `BACKUP_FILE` | `flipkart-backup.sql` |
| Restore database | `RESTORE_DATABASE` | `flipkart_restore` |
| MySQL port | Port | TCP 3306 |

**Prerequisites:** A fresh Ubuntu 24.04 LTS practice VM, SSH access, sudo permissions and connectivity to Ubuntu package repositories. Keep MySQL local to the VM; do not open port 3306 to the public internet. Use fictional practice data.

## 3. Install MySQL 8.0

Run these commands in the Ubuntu terminal.

```bash
sudo apt-get update
sudo apt-get install mysql-server-8.0 -y
mysql --version
```

Check that the version is 8.0.x. The patch version depends on the available Ubuntu updates.

### MySQL service management

| Command | Explanation |
|---|---|
| `sudo systemctl status mysql` | Check service status. |
| `sudo systemctl start mysql` | Start MySQL. |
| `sudo systemctl stop mysql` | Stop MySQL. |
| `sudo systemctl restart mysql` | Restart MySQL. |
| `sudo systemctl enable mysql` | Enable automatic startup after reboot. |

Keep the service running for the remaining practical steps.

## 4. Connect to MySQL

```bash
sudo mysql
```

On a standard fresh Ubuntu package installation, the local MySQL root account uses socket authentication. This is why we can connect using sudo without setting a separate root password.

```sql
SELECT VERSION();
SHOW DATABASES;
```

**Remember:** Run SQL statements at the MySQL prompt. Run Linux commands in the Ubuntu terminal. Use `exit;` to return to the terminal.

## 5. Create a database and table

**Generic syntax:**

```sql
CREATE DATABASE DATABASE_NAME;
USE DATABASE_NAME;
```

**Example used in our lecture:**

```sql
CREATE DATABASE flipkart;
USE flipkart;

CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2)
);

INSERT INTO products VALUES
(1, 'Laptop', 45000.00),
(2, 'Mobile', 20000.00),
(3, 'Headphones', 1500.00);

SHOW TABLES;
SELECT * FROM products;
```

| SQL command | Explanation |
|---|---|
| `SHOW DATABASES;` | List databases. |
| `USE DATABASE_NAME;` | Select a database. |
| `SHOW TABLES;` | List tables in the selected database. |
| `DESCRIBE TABLE_NAME;` | View table structure. |
| `SELECT * FROM TABLE_NAME;` | Display all records. |

## 6. Create MySQL users and assign permissions

### A. Application user

**Generic syntax:**

```sql
CREATE USER 'USERNAME'@'localhost' IDENTIFIED BY 'PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE ON DATABASE_NAME.* TO 'USERNAME'@'localhost';
```

**Example used in our lecture:**

Run as MySQL root. Replace `YOUR_STRONG_PASSWORD` with your own unique password before executing. Do not display real passwords in recorded videos or GitHub.

```sql
CREATE USER 'flipkartuser'@'localhost' IDENTIFIED BY 'YOUR_STRONG_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE ON flipkart.* TO 'flipkartuser'@'localhost';
SHOW GRANTS FOR 'flipkartuser'@'localhost';
```

### B. Read-only user

```sql
CREATE USER 'readonlyuser'@'localhost' IDENTIFIED BY 'ANOTHER_STRONG_PASSWORD';
GRANT SELECT ON flipkart.* TO 'readonlyuser'@'localhost';
SHOW GRANTS FOR 'readonlyuser'@'localhost';
```

Use a different strong password. Both users are limited to local connections.

### Understand permissions

| Permission | Meaning |
|---|---|
| SELECT | Read records. |
| INSERT | Add records. |
| UPDATE | Modify records. |
| DELETE | Remove records. |
| CREATE | Create database objects when granted at the relevant scope. |
| DROP | Remove database objects when granted at the relevant scope. |

`flipkart.*` means all applicable objects inside the flipkart database. Avoid granting global administrator permissions.

### Test the read-only user

Exit the MySQL root session:

```sql
exit;
```

Run in the Ubuntu terminal:

```bash
mysql -u readonlyuser -p flipkart
```

Enter the read-only user's password when prompted.

```sql
SELECT * FROM products;
INSERT INTO products VALUES (4, 'Keyboard', 1000.00);
exit;
```

Expected result: SELECT succeeds; INSERT fails with a permission error. No fourth record should be created. If it succeeds, review the user's grants.

### Other user management commands

Run these inside MySQL as root (`sudo mysql` from the Ubuntu terminal).

| Generic syntax | Explanation |
|---|---|
| `SELECT user, host FROM mysql.user;` | List accounts. |
| `SHOW GRANTS FOR 'USERNAME'@'localhost';` | Check assigned privileges. |
| `ALTER USER 'USERNAME'@'localhost' IDENTIFIED BY 'NEW_PASSWORD';` | Change a user's password. |
| `REVOKE DELETE ON DATABASE_NAME.* FROM 'USERNAME'@'localhost';` | Remove DELETE permission. |
| `DROP USER 'USERNAME'@'localhost';` | Remove an account when no longer needed. |

**Example used in our lecture – revoke DELETE:**

```sql
REVOKE DELETE ON flipkart.* FROM 'flipkartuser'@'localhost';
SHOW GRANTS FOR 'flipkartuser'@'localhost';
exit;
```

We don't need to run FLUSH PRIVILEGES after CREATE USER, GRANT or REVOKE.

## 7. Take a MySQL database backup

A backup is a copy of our data that we can use to recover when data is lost or damaged.

`mysqldump` exports database definitions and records into a SQL file.

Run backup commands in the Ubuntu terminal, not inside MySQL.

**Generic syntax:**

```bash
sudo mysqldump --single-transaction DATABASE_NAME > BACKUP_FILE.sql
```

**Example used in our lecture:**

```bash
umask 077
sudo mysqldump --single-transaction flipkart > flipkart-backup.sql
echo $?
ls -lh flipkart-backup.sql
```

The exit code should be 0. A nonempty file alone doesn't prove the backup succeeded. The umask restricts permissions on newly created backup files. Use a new filename if the file already exists to avoid overwriting an earlier backup.

| Backup command | Purpose |
|---|---|
| `sudo mysqldump --single-transaction flipkart > flipkart-backup.sql` | Back up the practice database. |
| `sudo mysqldump --single-transaction flipkart products > products-backup.sql` | Back up only the products table. |

The single-transaction option supports consistent logical backups of transactional tables such as InnoDB; avoid schema changes during the dump. This simple database backup does not include MySQL accounts or all server settings.

## 8. Restore a MySQL database

Let's restore our backup to a **new empty database**, rather than deleting or overwriting the original database.

```mermaid
flowchart LR
    A[flipkart database] -->|mysqldump| B[flipkart-backup.sql]
    B -->|mysql import| C[flipkart_restore database]
```

### Step 1: Create the restore database

Open MySQL using `sudo mysql`.

```sql
CREATE DATABASE flipkart_restore;
exit;
```

If the restore database already exists, choose a fresh database name and use it consistently.

### Step 2: Import the backup

**Generic syntax:**

```bash
sudo mysql RESTORE_DATABASE < BACKUP_FILE.sql
```

**Example used in our lecture:**

```bash
sudo mysql flipkart_restore < flipkart-backup.sql
echo $?
```

### Step 3: Verify the restored records

Open MySQL using `sudo mysql`.

```sql
USE flipkart_restore;
SHOW TABLES;
SELECT * FROM products;
SELECT COUNT(*) FROM products;
exit;
```

Expected result: the original three product records are available in the restored database.

## 9. Quick revision

| Operation | Command / tool |
|---|---|
| Admin login | `sudo mysql` |
| User login | `mysql -u USERNAME -p` |
| Create database | CREATE DATABASE |
| Create user | CREATE USER |
| Assign permission | GRANT |
| Remove permission | REVOKE |
| Check permissions | SHOW GRANTS |
| Backup | mysqldump |
| Restore | mysql with input redirection |

## 10. Important points

- MySQL users are different from Google Cloud IAM users and Linux users.
- Do not expose TCP 3306 publicly. No external database access is needed in today's lab.
- Don't store real passwords or SQL backups in a public GitHub repository.
- In production, keep encrypted backups outside the database VM and test restores regularly.
- Keep the practice VM if needed for the next lecture. Otherwise, save the files you need securely, then delete the practice VM and check for remaining disks and other billable resources.

## Official references

- [Install MySQL on Ubuntu](https://ubuntu.com/server/docs/how-to/databases/install-mysql/)
- [Ubuntu 24.04 MySQL 8.0 package](https://packages.ubuntu.com/noble/mysql-server-8.0)
- [MySQL user and privilege management](https://dev.mysql.com/doc/refman/8.0/en/creating-accounts.html)
- [MySQL backup using mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
- [Restore SQL backups](https://dev.mysql.com/doc/refman/8.0/en/reloading-sql-format-dumps.html)

---

**RushiInfotech | GCP Zero to Production**
