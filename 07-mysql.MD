# MySQL

## Purpose

MySQL stores the relational data used by the Shipping service: schemas for shipping, country, and city information.

Unlike MongoDB documents, MySQL tables use fixed columns and relationships. The application loads SQL scripts to create the schema and seed records.

## Prerequisites

- Rocky Linux 9 or RHEL 9.
- Root or `sudo` access.
- TCP port `3306` allowed between MySQL and Shipping.
- The private IP of the MySQL server recorded.

## Step 1: Install and start MySQL

```shell
dnf install mysql-server -y
systemctl enable mysqld
systemctl start mysqld
systemctl status mysqld
```

**`mysql-server`** is the database daemon. **`mysql`** is the command-line client and may be a separate package on an application server.

Verify `mysqld` is running before changing credentials.

## Step 2: Secure and set the root password

Start the interactive security script:

```shell
mysql_secure_installation
```

The prompts configure password policy and remove unnecessary database access. Suggested choices for this lab:

1. Choose whether to enable the password validation component. For a simple lab, `n` is acceptable.
2. Enter a root password and repeat it.
3. Remove anonymous users: `y`.
4. Disallow remote root login for the first run: `y`.
5. Remove the `test` database: `y`.
6. Reload privilege tables: `y`.

Use a password consistently in the lab. The original commands use `RoboShop@1` for a remote Shipping user. If you choose another password, use that value everywhere.

## Step 3: Inspect the local database

Connect locally:

```shell
mysql -u root -p
```

Enter the password at the prompt. From the SQL prompt:

```sql
SHOW DATABASES;
```

This lists databases, not tables. Select a database before listing tables:

```sql
USE <database_name>;
SHOW TABLES;
SELECT * FROM <table_name>;
```

Exit:

```sql
quit
```

## Step 4: Create remote access for the application

The service will load data and can connect from the Shipping server. Create an explicit remote account:

```sql
CREATE USER 'root'@'%' IDENTIFIED BY 'RoboShop@1';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

**Why `%` is used:** `%` means MySQL will accept this username from any client host. This is convenient for a controlled training subnet but should not be used in production.

Using `root` remotely is unsafe. The lab does this to simplify setup, but a real system should create a limited application account and grant it only the required database privileges.

## Step 5: Verify remote connectivity

From the Shipping server, install the client if required:

```shell
dnf install mysql -y
```

Test the connection:

```shell
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 -e "SHOW DATABASES;"
```

A database list proves that TCP networking, credentials, and MySQL privileges are working.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| `mysqld` does not start | `systemctl status mysqld` and `journalctl -u mysqld` | Fix configuration or storage errors from the final log lines |
| Access denied from Shipping | MySQL users and password | Check `CREATE USER`, `%` host, and exact password |
| Connection times out | Firewall and security group | Allow TCP 3306 only between required lab servers |
| Root login is rejected locally | password and socket authentication | Connect as `root` with `mysql -u root -p` or use `sudo mysql` if local socket authentication is configured |
