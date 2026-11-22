# Redis

Redis provides the in-memory cache and key-value data store used by the application.

## Enable Redis 7

```shell
dnf module disable redis -y
dnf module enable redis:7 -y
dnf install redis -y
```

## Allow remote connections

Edit `/etc/redis/redis.conf`:

```shell
vim /etc/redis/redis.conf
```

Set:

```text
bind 0.0.0.0
protected-mode no
```

## Start Redis

```shell
systemctl enable redis
systemctl start redis
systemctl status redis
```
