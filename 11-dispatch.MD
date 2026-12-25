# Dispatch

## Purpose

Dispatch is a background worker written in Go. It connects to RabbitMQ and consumes payment events, then performs asynchronous dispatch processing.

## Prerequisites

- RabbitMQ is running.
- The `roboshop` application user exists.
- TCP `5672` is allowed between Dispatch and RabbitMQ.
- The RabbitMQ private IP is recorded.

## Step 1: Install Go

```shell
dnf install golang -y
go version
```

Go can compile the service into a standalone executable.

## Step 2: Create the service account

```shell
useradd --system --home /app --shell /sbin/nologin dispatch
mkdir /app
chown -R dispatch:dispatch /app
```

## Step 3: Download and extract

```shell
curl -fL -o /tmp/dispatch.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/dispatch-v3.zip?raw=true
cd /app
unzip -o /tmp/dispatch.zip
ls -l
```

The archive should contain `main.go` and source files. The archive does not include `go.mod`.

## Step 4: Create the Go module and dependencies

```shell
cd /app
go mod init dispatch
go mod tidy
go build
ls -l dispatch
```

- `go mod init dispatch` creates `go.mod` and defines the module name.
- `go mod tidy` reads imports and adds required packages to `go.mod` and `go.sum`.
- `go build` compiles `main.go` and writes an executable named `dispatch`.

Set ownership:

```shell
chown -R dispatch:dispatch /app
```

## Step 5: Register the systemd service

```shell
vim /etc/systemd/system/dispatch.service
```

Enter:

```ini
[Unit]
Description=Dispatch Service

[Service]
User=dispatch
Environment=AMQP_HOST=<RABBITMQ-SERVER-IP>
Environment=AMQP_USER=roboshop
Environment=AMQP_PASS=roboshop123
ExecStart=/app/dispatch
SyslogIdentifier=dispatch

[Install]
WantedBy=multi-user.target
```

Replace `<RABBITMQ-SERVER-IP>` with the broker private IP.

## Step 6: Start and verify

```shell
systemctl daemon-reload
systemctl enable dispatch
systemctl start dispatch
systemctl status dispatch
```

Inspect Dispatch logs:

```shell
journalctl -u dispatch --no-pager -n 100
```

On RabbitMQ, watch queue activity:

```shell
rabbitmqctl list_queues
watch -n 1 'rabbitmqctl list_queues'
```

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| `go mod tidy` cannot download modules | network and Go proxy configuration | Confirm DNS and outbound HTTPS access |
| Dispatch cannot authenticate | AMQP variables | Verify the `roboshop` user and password on RabbitMQ |
| Dispatch connects but no queue is consumed | Payment and queue names | Verify Payment publishes and Dispatch reads the expected queue |
| Executable exits immediately | `journalctl -u dispatch` | Check host, credentials, and `/app/dispatch` ownership or permissions |

## Build and dependencies

Dispatch uses `main.go` and imported Go packages. `go mod init` creates module metadata, `go mod tidy` resolves dependencies, and `go build` creates `/app/dispatch`.
