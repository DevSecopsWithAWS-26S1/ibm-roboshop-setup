# User

The User service handles registration and login data.

## Install Node.js

```shell
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
```

## Download the application

```shell
useradd --system --home /app --shell /sbin/nologin user
mkdir /app
curl -fL -o /tmp/user.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/user-v3.zip?raw=true
cd /app
unzip -o /tmp/user.zip
npm install
```

## Register the service

```shell
vi /etc/systemd/system/user.service
```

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

Replace both server placeholders:

```shell
systemctl daemon-reload
systemctl enable user
systemctl start user
systemctl status user
```

## Build and dependencies

User uses Node.js and npm. The `package.json` file lists its Node.js dependencies; after extracting the archive, run `npm install` in `/app` to install them. This service does not need a separate compile step: systemd runs `/app/server.js` with Node.js.
