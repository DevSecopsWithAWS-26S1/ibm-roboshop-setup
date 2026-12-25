# MongoDB

## Purpose

MongoDB is the document database used by the Catalogue and User services. Catalogue reads product information from MongoDB, while User reads and writes account data. Catalogue and User do not store database files locally.

## Learning outcome

After this exercise, you will be able to create a package repository, install and start MongoDB, expose it on a private network interface, and verify that it is listening.

## Prerequisites

- A Rocky Linux 9 or RHEL 9 server.
- Root or `sudo` access.
- Network access to the Catalogue and User servers.
- TCP port `27017` allowed in the lab firewall or security group.

Do not continue until the database server's private IP has been recorded.

## Step 1: Create the MongoDB package repository

```shell
vi /etc/yum.repos.d/mongo.repo
```

**What this step does:** `vi` opens a repository configuration file. DNF reads this file and discovers MongoDB packages from the MongoDB repository.

Enter the following content in insert mode:

```ini
[mongodb-org-7.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/9/mongodb-org/7.0/x86_64/
enabled=1
gpgcheck=0
```

The settings mean:

- `baseurl` is the package source for Red Hat 9 x86_64 packages;
- `enabled=1` makes this repository available to DNF;
- `gpgcheck=0` disables package signature checking in this lab. Do not use this setting in a production system without a reviewed signing-key policy.

Save and exit `vi` with `Esc`, `:wq`, and `Enter`.

## Step 2: Install MongoDB
```shell
dnf install mongodb-org -y
```

**Why `dnf` is used:** MongoDB is not sufficient after it is only downloaded. DNF installs its server files, configuration, and systemd unit.

**What `mongodb-org` contains:** the server and supporting MongoDB packages. The `mongod` service is the database server process.

## Step 3: Enable and start MongoDB

```shell
systemctl enable mongod
systemctl start mongod
```

`systemctl enable` creates the startup relationship so the database starts after a reboot. `systemctl start` starts it immediately.

Check the result:

```shell
systemctl status mongod
```

The status should show `active (running)` and a recent start time. If it does not, continue to the troubleshooting section instead of installing the package again.

## Step 4: Confirm the local listener

```shell
netstat -lntp | grep 27017
```

Before the network configuration is changed, MongoDB normally listens only on `127.0.0.1:27017`. It is not yet reachable from Catalogue or User.

## Step 5: Allow remote application connections
Open `/etc/mongod.conf`:

```shell
vi /etc/mongod.conf
```

Change the listen address from `127.0.0.1` to `0.0.0.0`, then restart MongoDB:

```shell
systemctl restart mongod
systemctl status mongod
```

**Meaning of `0.0.0.0`:** it tells MongoDB to listen on every IPv4 interface on the server. Catalogue and User can then connect using the MongoDB private IP.

Confirm the listen state:

```shell
netstat -lntp | grep 27017
```

The listener should now include `0.0.0.0:27017`.

## Step 6: Test MongoDB from another server

From the Catalogue server:

```shell
mongosh --host <MONGODB-SERVER-IP>
```

If a shell prompt appears, remote network connectivity works. Exit with:

```javascript
exit
```

The `mongosh` client is not a database dependency for the MongoDB server itself. It is installed separately on Catalogue when seed data is loaded.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| `dnf` cannot find MongoDB packages | `/etc/yum.repos.d/mongo.repo` | Confirm the file name, base URL, and network DNS access |
| `mongod` fails to start | `systemctl status mongod` and `journalctl -u mongod` | Read the final log lines; correct configuration syntax or file permissions |
| Catalogue cannot connect remotely | MongoDB port, IP address, firewall, and `bindIp` | Confirm `0.0.0.0`, port 27017, and private-network firewall rules |
| MongoDB listens only on localhost | `/etc/mongod.conf` | Change `bindIp: 127.0.0.1` to `bindIp: 0.0.0.0`, then restart |
