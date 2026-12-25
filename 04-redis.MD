# Redis

## Purpose

Redis stores active cart and session information in memory. It is used by the Cart and User services. Redis is fast because it keeps data in RAM. It is not a permanent catalogue or account database; that is why its role is separated from MongoDB and MySQL.

## Prerequisites

- Rocky Linux 9 or RHEL 9.
- Root or `sudo` access.
- TCP port `6379` allowed between Redis and the application servers.
- The private IP of the Redis server recorded.

## Step 1: Select Redis 7

```shell
dnf module disable redis -y
dnf module enable redis:7 -y
dnf install redis -y
```

**Why disable first:** the server may otherwise resolve to a distribution default module. Disabling Redis removes that default selection; enabling `redis:7` explicitly selects the version used in this lab.

## Step 2: Change the network listener

Open the configuration:

```shell
vim /etc/redis/redis.conf
```

Find and set:

```text
bind 0.0.0.0
protected-mode no
```

**`bind 0.0.0.0`** allows Redis to accept connections through all IPv4 interfaces.

**`protected-mode no`** disables Redis's network protection mode. This setting is suitable only for an isolated, trusted lab network. In a shared or production environment, use firewall rules and stronger Redis security controls.

## Step 3: Start and enable Redis

```shell
systemctl enable redis
systemctl start redis
systemctl status redis
```

`enable` configures startup on reboot; `start` starts it now.

## Step 4: Verify Redis

Check the listener:

```shell
netstat -lntp | grep 6379
```

Test Redis locally:

```shell
redis-cli ping
```

The result `PONG` means the Redis process is answering commands. Test it from Cart or User:

```shell
redis-cli -h <REDIS-SERVER-IP> ping
```

The remote result should also be `PONG`.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Redis does not start | `systemctl status redis` and `journalctl -u redis` | Read the final configuration error and verify `/etc/redis/redis.conf` syntax |
| Remote connection fails | Port 6379 and Redis `bind` setting | Confirm `bind 0.0.0.0`, firewall access, and the private IP |
| Redis is listening only on localhost | `/etc/redis/redis.conf` | Change `bind` to `0.0.0.0`, restart Redis, and test again |
