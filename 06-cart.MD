# Cart

## Purpose

The Cart service manages the active shopping cart. It stores cart data in Redis and requests product details from the Catalogue service.

## Prerequisites

- Redis is running on TCP `6379`.
- Catalogue is running on TCP `8080`.
- Private IP addresses for Redis and Catalogue are recorded.
- TCP `8080` is allowed for frontend and Cart API traffic.

## Step 1: Install Node.js

```shell
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
node --version
npm --version
```

## Step 2: Create the service account

```shell
useradd --system --home /app --shell /sbin/nologin cart
mkdir /app
chown -R cart:cart /app
```

## Step 3: Download, extract, and install dependencies

```shell
curl -fL -o /tmp/cart.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/cart-v3.zip?raw=true
cd /app
unzip -o /tmp/cart.zip
npm install
chown -R cart:cart /app
```

## Step 4: Register the systemd service

```shell
vi /etc/systemd/system/cart.service
```

Enter:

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

Replace the placeholders:

- `REDIS_HOST` identifies where cart state is stored.
- `CATALOGUE_HOST` identifies the product API.
- `CATALOGUE_PORT=8080` identifies the product API port.

## Step 5: Start and verify

```shell
systemctl daemon-reload
systemctl enable cart
systemctl start cart
systemctl status cart
netstat -lntp | grep 8080
```

Test local endpoints:

```shell
curl http://localhost:8080/health
```

Test dependencies from the Cart server:

```shell
redis-cli -h <REDIS-SERVER-IP> ping
curl http://<CATALOGUE-SERVER-IP>:8080/health
```

Both dependency checks must work before Cart can handle a complete shopping flow.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Cart cannot reach Redis | `REDIS_HOST`, port 6379 | Confirm Redis remote connectivity and firewall |
| Cart cannot read products | `CATALOGUE_HOST`, port 8080 | Confirm Catalogue is active and reachable |
| Health endpoint is unavailable | Cart systemd unit | Review `systemctl status cart` and `journalctl -u cart` |

## Build and dependencies

Cart uses Node.js and npm. npm reads `package.json`; `npm install` installs dependencies. There is no compile step, and systemd starts `/app/server.js`.
