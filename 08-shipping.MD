# Shipping

## Purpose

The Shipping service calculates delivery cost and reads shipping reference data from MySQL. It also calls the Cart service to identify the cart being shipped.

## Prerequisites

- Cart is running on port `8080`.
- MySQL is running on port `3306` and allows the Shipping server.
- Private IP addresses for Cart and MySQL are recorded.
- TCP `8080` is allowed for frontend-to-Shipping traffic.

## Step 1: Install Java and Maven

```shell
dnf install maven -y
mvn --version
java --version
```

Maven builds Java projects and resolves dependencies. Java runs the built JAR.

## Step 2: Create the application account and directory

```shell
useradd --system --home /app --shell /sbin/nologin shipping
mkdir /app
chown -R shipping:shipping /app
```

## Step 3: Download, extract, and build

```shell
curl -fL -o /tmp/shipping.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/shipping-v3.zip?raw=true
cd /app
unzip -o /tmp/shipping.zip
mvn clean package
```

`mvn clean package`:

- removes previous build output;
- reads `pom.xml`;
- downloads Java dependencies;
- compiles source code;
- creates `target/shipping-1.0.jar`.

Move the JAR to a stable path:

```shell
mv target/shipping-1.0.jar shipping.jar
chown -R shipping:shipping /app
```

## Step 4: Install the MySQL client and load data

```shell
dnf install mysql -y
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/schema.sql
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/app-user.sql
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/master-data.sql
```

These statements execute SQL files in order:

1. `schema.sql` creates the database objects.
2. `app-user.sql` creates the database application account or permissions.
3. `master-data.sql` loads country, city, or shipping seed records.

If you changed the MySQL password, replace `RoboShop@1` with the password selected in the MySQL lab.

## Step 5: Register and configure systemd

```shell
vi /etc/systemd/system/shipping.service
```

Enter:

```ini
[Unit]
Description=Shipping Service

[Service]
User=shipping
Environment=CART_ENDPOINT=<CART-SERVER-IP>:8080
Environment=DB_HOST=<MYSQL-SERVER-IP>
ExecStart=/bin/java -jar /app/shipping.jar
SyslogIdentifier=shipping

[Install]
WantedBy=multi-user.target
```

Replace both placeholders:

- `CART_ENDPOINT` uses `<IP>:8080`, not a URL;
- `DB_HOST` contains only the MySQL server IP.

## Step 6: Start and verify

```shell
systemctl daemon-reload
systemctl enable shipping
systemctl start shipping
systemctl status shipping
netstat -lntp | grep 8080
```

Verify dependencies:

```shell
curl http://<CART-SERVER-IP>:8080/health
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 -e "SHOW DATABASES;"
```

Then test the local Shipping health endpoint:

```shell
curl http://localhost:8080/health
```

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Maven build fails | Maven output and `pom.xml` | Resolve dependency or Java version errors shown in the final build lines |
| Shipping cannot read MySQL | `DB_HOST`, credentials, SQL seed scripts | Verify port 3306 and run the SQL scripts again |
| Shipping cannot reach Cart | `CART_ENDPOINT` | Use `Cart-IP:8080`; verify Cart and firewall rules |
| Service starts then exits | `systemctl status shipping` | Read `journalctl -u shipping --no-pager -n 100` |

## Build and dependencies

Shipping uses Java and Maven. Maven reads `pom.xml`, resolves dependencies, compiles code, and creates `target/shipping-1.0.jar`. systemd runs `/app/shipping.jar` with Java.
