# MySQL

MySQL stores the shipping, country, and city data used by the application.

## Install and start MySQL

```shell
dnf install mysql-server -y
systemctl enable mysqld
systemctl start mysqld
```

## Set the root password

Use a strong password for a shared environment. This lab uses `RoboShop@1` for consistency.

```shell
mysql_secure_installation --set-root-pass RoboShop@1
```

Verify the service:

```shell
systemctl status mysqld
```
