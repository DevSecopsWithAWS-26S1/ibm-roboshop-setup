# Catalogue

The Catalogue service returns the product list and reads product data from MongoDB.

## Install Node.js

```shell
dnf module list nodejs
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
```

## Create the application user

```shell
useradd --system --home /app --shell /sbin/nologin catalogue
mkdir /app
```

## Download and prepare the application

```shell
curl -fL -o /tmp/catalogue.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/catalogue-v3.zip?raw=true
cd /app
unzip -o /tmp/catalogue.zip
npm install
```

## Register the systemd service

```shell
vim /etc/systemd/system/catalogue.service
```

```ini
[Unit]
Description=Catalogue Service

[Service]
User=catalogue
Environment=MONGO=true
Environment=MONGO_URL="mongodb://<MONGODB-SERVER-IP>:27017/catalogue"
ExecStart=/bin/node /app/server.js
SyslogIdentifier=catalogue

[Install]
WantedBy=multi-user.target
```

Replace `<MONGODB-SERVER-IP>` with the MongoDB server IP.

```shell
systemctl daemon-reload
systemctl enable catalogue
systemctl start catalogue
systemctl status catalogue
```

## Load the product data

Create the MongoDB repository and install the shell:

```shell
vim /etc/yum.repos.d/mongo.repo
```

```ini
[mongodb-org-7.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/9/mongodb-org/7.0/x86_64/
enabled=1
gpgcheck=0
```

```shell
dnf install mongodb-mongosh -y
mongosh --host <MONGODB-SERVER-IP> </app/db/master-data.js
```

## Build and dependencies

Catalogue uses Node.js and npm. The `package.json` file lists its Node.js dependencies; after extracting the archive, run `npm install` in `/app` to install them. This service does not need a separate compile step: systemd runs `/app/server.js` with Node.js.
