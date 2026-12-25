# Catalogue

## Purpose

The Catalogue service returns product information. It reads product records from MongoDB and exposes them as HTTP JSON to the frontend or other application services.

## Prerequisites

- MongoDB is running and reachable on port `27017`.
- The private IP of the MongoDB server is recorded.
- TCP port `8080` is allowed from the frontend and Cart server.
- Root or `sudo` access on the Catalogue server.

## Step 1: Install Node.js 20

```shell
dnf module list nodejs
dnf module disable nodejs -y
dnf module enable nodejs:20 -y
dnf install nodejs -y
node --version
npm --version
```

**Node.js** executes the JavaScript server. **npm** installs packages listed in `package.json`. The module commands ensure that Node.js 20 is selected instead of another distribution default.

## Step 2: Create the application user and directory

```shell
useradd --system --home /app --shell /sbin/nologin catalogue
mkdir /app
chown -R catalogue:catalogue /app
```

The `catalogue` account has no interactive login shell. The service is started by systemd as this limited account. `/app` holds the extracted code.

If the account already exists, `useradd` reports an error and you can continue after verifying the account.

## Step 3: Download and extract the application

```shell
curl -fL -o /tmp/catalogue.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/catalogue-v3.zip?raw=true
cd /app
unzip -o /tmp/catalogue.zip
chown -R catalogue:catalogue /app
```

**`curl -fL`** downloads the archive and fails on HTTP errors while following redirects.

**`unzip -o`** extracts files and overwrites an existing copy.

## Step 4: Install Node.js dependencies

```shell
cd /app
npm install
```

`package.json` names the required modules. npm creates `node_modules/` and the dependency lock state. This is preparation, not application startup.

## Step 5: Create the systemd service

Open a unit file:

```shell
vi /etc/systemd/system/catalogue.service
```

Enter:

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

Replace `<MONGODB-SERVER-IP>` with the actual MongoDB private IP.

- `MONGO=true` tells the application to use MongoDB.
- `MONGO_URL` contains the protocol, host, port, and database name.
- `ExecStart` is the exact process systemd starts.
- `SyslogIdentifier=catalogue` makes service log lines easy to filter.

## Step 6: Register and start the service

```shell
systemctl daemon-reload
systemctl enable catalogue
systemctl start catalogue
systemctl status catalogue
```

`daemon-reload` makes systemd read the new unit file. `enable` provides startup at boot. `start` starts the process now.

## Step 7: Load the product data

Create the MongoDB repository if it is not already present:

```shell
vi /etc/yum.repos.d/mongo.repo
```

Use the repository configuration shown in the MongoDB guide, then install the MongoDB shell:

```shell
dnf install mongodb-mongosh -y
mongosh --host <MONGODB-SERVER-IP> </app/db/master-data.js
```

The redirection `< /app/db/master-data.js` sends the JavaScript seed file to MongoDB Shell. The script creates or updates catalogue records.

## Step 8: Verify the service

Check systemd and the listening port:

```shell
systemctl status catalogue
netstat -lntp | grep 8080
```

Test locally:

```shell
curl http://localhost:8080/health
curl http://localhost:8080/products
```

Use `/health` to verify process responsiveness and `/products` to verify the MongoDB query path.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Service is inactive | `systemctl status catalogue` | Read `ExecStart` and the journal |
| MongoDB connection fails | `MONGO_URL`, MongoDB IP, port 27017 | Confirm MongoDB is reachable and listening remotely |
| Package installation fails | npm output and `/app/package.json` | Confirm Node.js 20 is active and network access works |
| Health works but products fail | `/app/db/master-data.js` and MongoDB | Run the seed script and inspect MongoDB records |

## Build and dependencies

Catalogue is a Node.js application. npm reads `package.json`; `npm install` installs dependencies. There is no compile step. systemd starts `/app/server.js` with Node.js.
