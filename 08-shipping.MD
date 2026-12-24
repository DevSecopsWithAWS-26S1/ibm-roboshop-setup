# Shipping

The Shipping service calculates delivery cost using Cart and MySQL data.

## Install Java and Maven

```shell
dnf install maven -y
```

## Download and build the application

```shell
useradd --system --home /app --shell /sbin/nologin shipping
mkdir /app
curl -fL -o /tmp/shipping.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/shipping-v3.zip?raw=true
cd /app
unzip -o /tmp/shipping.zip
mvn clean package
mv target/shipping-1.0.jar shipping.jar
```

## Register the service

```shell
vi /etc/systemd/system/shipping.service
```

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

Replace both placeholders, then start the service:

```shell
systemctl daemon-reload
systemctl enable shipping
systemctl start shipping
```

## Load MySQL data

Install the MySQL client:

```shell
dnf install mysql -y
```

Load the schema and application data:

```shell
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/schema.sql
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/app-user.sql
mysql -h <MYSQL-SERVER-IP> -uroot -pRoboShop@1 < /app/db/master-data.sql
systemctl restart shipping
systemctl status shipping
```

## Build and dependencies

Shipping uses Java and Maven. Maven reads `pom.xml` for project settings and dependencies; run `mvn clean package` from `/app` to resolve dependencies, compile the code, and create `target/shipping-1.0.jar`. The setup commands then move the JAR to `/app/shipping.jar`, which systemd starts with Java.
