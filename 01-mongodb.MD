# MongoDB

MongoDB stores application data as JSON-style documents in collections.

## Create the repository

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

## Install and start MongoDB

```shell
dnf install mongodb-org -y
systemctl enable mongod
systemctl start mongod
```

## Allow remote application connections

Open `/etc/mongod.conf`:

```shell
vim /etc/mongod.conf
```

Change the listen address from `127.0.0.1` to `0.0.0.0`, then restart MongoDB:

```shell
systemctl restart mongod
systemctl status mongod
```
