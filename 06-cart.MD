# Cart

The Cart service keeps active shopping sessions and reads product information from Catalogue.

## Install Node.js

```shell
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
```

## Download the application

```shell
useradd --system --home /app --shell /sbin/nologin cart
mkdir /app
curl -fL -o /tmp/cart.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/cart-v3.zip?raw=true
cd /app
unzip -o /tmp/cart.zip
npm install
```

## Register the service

```shell
vi /etc/systemd/system/cart.service
```

```ini
[Unit]
Description=Cart Service

[Service]
User=cart
Environment=REDIS_HOST=<REDIS-SERVER-IP>
Environment=CATALOGUE_HOST=<CATALOGUE-SERVER-IP>
Environment=CATALOGUE_PORT=8080
ExecStart=/bin/node /app/server.js
SyslogIdentifier=cart

[Install]
WantedBy=multi-user.target
```

Replace the Redis and Catalogue placeholders:

```shell
systemctl daemon-reload
systemctl enable cart
systemctl start cart
systemctl status cart
```

## Build and dependencies

Cart uses Node.js and npm. The `package.json` file lists its Node.js dependencies; after extracting the archive, run `npm install` in `/app` to install them. This service does not need a separate compile step: systemd runs `/app/server.js` with Node.js.
