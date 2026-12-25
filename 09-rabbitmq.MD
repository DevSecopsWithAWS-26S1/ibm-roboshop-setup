# RabbitMQ

## Purpose

RabbitMQ is a message broker. The Payment service publishes a completed-payment event. The Dispatch service consumes that event and processes it in the background. The services do not call Dispatch directly for this step.

## Prerequisites

- Rocky Linux 9 or RHEL 9.
- Root or `sudo` access.
- TCP port `5672` allowed between RabbitMQ, Payment, and Dispatch.
- The private IP of the RabbitMQ server recorded.

## Step 1: Add Erlang and RabbitMQ repositories

RabbitMQ uses Erlang internally. Create the repository file:

```shell
vi /etc/yum.repos.d/rabbitmq.repo
```

Add:

```ini
[modern-erlang]
name=modern-erlang-el9
baseurl=https://yum1.novemberain.com/erlang/el/9/$basearch
        https://yum2.novemberain.com/erlang/el/9/$basearch
        https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-erlang/rpm/el/9/$basearch
enabled=1
gpgcheck=0

[modern-erlang-noarch]
name=modern-erlang-el9-noarch
baseurl=https://yum1.novemberain.com/erlang/el/9/noarch
        https://yum2.novemberain.com/erlang/el/9/noarch
        https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-erlang/rpm/el/9/noarch
enabled=1
gpgcheck=0

[rabbitmq-el9]
name=rabbitmq-el9
baseurl=https://yum2.novemberain.com/rabbitmq/el/9/$basearch
        https://yum1.novemberain.com/rabbitmq/el/9/$basearch
        https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-server/rpm/el/9/$basearch
enabled=1
gpgcheck=0

[rabbitmq-el9-noarch]
name=rabbitmq-el9-noarch
baseurl=https://yum2.novemberain.com/rabbitmq/el/9/noarch
        https://yum1.novemberain.com/rabbitmq/el/9/noarch
        https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-server/rpm/el/9/noarch
enabled=1
gpgcheck=0
```

Save and exit `vi`. DNF will now find both Erlang and RabbitMQ packages.

## Step 2: Install and start RabbitMQ

```shell
dnf install rabbitmq-server -y
systemctl enable rabbitmq-server
systemctl start rabbitmq-server
systemctl status rabbitmq-server
```

RabbitMQ should show `active (running)`. The package installs the Erlang runtime and the broker daemon.

## Step 3: Create an application user

RabbitMQ includes a `guest` account for limited local use. The lab application needs an explicit account that can connect remotely:

```shell
rabbitmqctl add_user roboshop roboshop123
rabbitmqctl set_permissions -p / roboshop ".*" ".*" ".*"
rabbitmqctl list_users
```

**`add_user`** creates the username and password.

**`set_permissions -p /`** gives the user permissions on the default virtual host.

The three patterns after the username grant configure/write/read operations. These broad patterns are acceptable only for this isolated training environment. Use least-privilege permissions in production.

The application service uses:

```text
AMQP_USER=roboshop
AMQP_PASS=roboshop123
```

These credentials are lab-only values. Change them before use in a shared environment.

## Step 4: Inspect queues

```shell
rabbitmqctl list_queues
```

This returns queue names and message counts. To watch the list every second:

```shell
watch -n 1 'rabbitmqctl list_queues'
```

Stop watch mode with `Ctrl+C`.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Package repositories are unavailable | `/etc/yum.repos.d/rabbitmq.repo` and network DNS | Verify both URLs are reachable from the server |
| RabbitMQ is inactive | `systemctl status rabbitmq-server` | Run `journalctl -u rabbitmq-server --no-pager -n 100` |
| Payment or Dispatch authentication fails | username, password, and virtual host | Re-create or verify `roboshop`, and confirm AMQP environment values |
| Broker listens but the queue is empty | Payment/Dispatch logs | Test whether Payment published and whether Dispatch is connected |
