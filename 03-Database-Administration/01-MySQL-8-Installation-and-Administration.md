# Lecture 01 – MySQL 8.4 Installation and Administration

**Course:** GCP Zero to Production  
**Section 03:** Database Administration  
**Instructor:** Rushi  
**Training:** RushiInfotech

---

## 1. What is MySQL?

MySQL is a relational database management system used to store and retrieve data.

**Example:** Banking application – fund transfers and credit card information.

## 2. Lab configuration

| Parameter | Value used in our lecture |
|---|---|
| Project | `interns-project-cicd` |
| VM | `mysql` |
| Zone | `us-central1-f` |
| Machine type | `e2-medium` |
| OS | Ubuntu 26.04 LTS (amd64) |
| Linux user | `ubuntu` |
| MySQL | 8.4.13 |
| Port | 3306 |

## 3. Connect to the VM

From Google Cloud Shell (select your own lab project and authorized username):

```bash
gcloud config set compute/zone us-central1-f
gcloud compute ssh ubuntu@mysql
```

## 4. Install MySQL

```bash
sudo apt-get update
sudo apt-get install mysql-server -y
mysql --version
sudo systemctl status mysql
```

Press `q` to exit the status screen.

## 5. Set the MySQL root password

```bash
sudo mysql
```

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'YOUR_ROOT_PASSWORD';
EXIT;
```

```bash
mysql -u root -p
```

Replace password placeholders with your own strong passwords.

## 6. Create databases

```sql
CREATE DATABASE Fundstranser;
CREATE DATABASE creditcard;
SHOW DATABASES;
USE creditcard;
```

## 7. Create a read-only user

**Example:** The banking reporting team can view credit card information but cannot modify records.

```sql
CREATE USER 'readonlyuser'@'localhost' IDENTIFIED BY 'YOUR_READONLY_PASSWORD';
GRANT SELECT ON creditcard.* TO 'readonlyuser'@'localhost';
SHOW GRANTS FOR 'readonlyuser'@'localhost';
EXIT;
```

| Permission | Access |
|---|---|
| SELECT | Allowed |
| INSERT, UPDATE, DELETE | Denied |
| CREATE, DROP | Denied |

**Login as read-only user:**

```bash
mysql -u readonlyuser -p
```

```sql
SHOW DATABASES;
USE creditcard;
SHOW TABLES;
EXIT;
```

## 8. Additional practice – Backup and restore

From the Linux terminal:

```bash
umask 077
mysqldump -u root -p --single-transaction creditcard > creditcard-backup.sql
```

After a successful backup, create a separate database and restore:

```bash
mysql -u root -p -e "CREATE DATABASE creditcard_restore;"
mysql -u root -p creditcard_restore < creditcard-backup.sql
mysql -u root -p -e "SHOW TABLES FROM creditcard_restore;"
```

## 9. Errors faced in our lecture

| Error | Solution used |
|---|---|
| mysql-server not available on Debian | Used Ubuntu 26.04 LTS |
| sudo permission denied | Connected as the authorized ubuntu user |
| VM not found | Specified the correct zone |

> Use a test VM. Do not publish passwords or backups, and do not open MySQL port 3306 to the internet. Delete unused lab resources.
