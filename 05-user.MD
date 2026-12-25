# User

## Purpose

The User service handles registration and login. It stores account data in MongoDB and session or temporary data in Redis.

## Prerequisites

- MongoDB is available on TCP `27017`.
- Redis is available on TCP `6379`.
- Private IP addresses for both servers are recorded.
- TCP `8080` is allowed from the frontend and other application services.

## Step 1: Install Node.js

```shell
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
node --version
npm --version
```

Node.js executes the service and npm installs its JavaScript dependencies.

## Step 2: Create the service account and application directory

```shell
useradd --system --home /app --shell /sbin/nologin user
mkdir /app
chown -R user:user /app
```

The system account has no login shell and systemd will limit process ownership to it.

## Step 3: Download, extract, and prepare

```shell
curl -fL -o /tmp/user.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/user-v3.zip?raw=true
cd /app
unzip -o /tmp/user.zip
npm install
chown -R user:user /app
```

`package.json` in `/app` identifies dependencies. npm downloads and installs them.

## Step 4: Configure and register systemd

```shell
vi /etc/systemd/system/user.service
```

Enter:

```ini
[Unit]
Description=User Service

[Service]
User=user
Environment=MONGO=true
Environment=REDIS_URL='redis://<REDIS-SERVER-IP>:6379'
Environment=MONGO_URL="mongodb://<MONGODB-SERVER-IP>:27017/users"
ExecStart=/bin/node /app/server.js
SyslogIdentifier=user

[Install]
WantedBy=multi-user.target
```

Replace both placeholders:

- `<REDIS-SERVER-IP>` identifies the Redis host;
- `<MONGODB-SERVER-IP>` identifies the MongoDB database host.

The URL formats include the protocol, host, port, and database name. A mismatched host or port causes the corresponding connection to fail.

## Step 5: Start and verify

```shell
systemctl daemon-reload
systemctl enable user
systemctl start user
systemctl status user
netstat -lntp | grep 8080
```

Test locally:

```shell
curl http://localhost:8080/health
```

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| MongoDB connection fails | `MONGO_URL` and MongoDB port | Verify IP, port `27017`, and remote listener |
| Redis connection fails | `REDIS_URL` and Redis port | Verify IP, port `6379`, and Redis listener |
| Service exits repeatedly | `systemctl status user` | Read `journalctl -u user --no-pager -n 100` |
| npm dependencies fail | network or Node.js version | Confirm Node.js 20 and package downloads |

## Build and dependencies

User uses Node.js and npm. npm reads `package.json`; `npm install` prepares dependencies. systemd starts `/app/server.js` with Node.js.
