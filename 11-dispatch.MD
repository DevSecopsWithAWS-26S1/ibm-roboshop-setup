# Dispatch

The Dispatch service is written in Go and consumes payment messages from RabbitMQ.

## Install Go

```shell
dnf install golang -y
```

## Download and build the application

```shell
useradd --system --home /app --shell /sbin/nologin dispatch
mkdir /app
curl -fL -o /tmp/dispatch.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/dispatch-v3.zip?raw=true
cd /app
unzip -o /tmp/dispatch.zip
go mod init dispatch
go mod tidy
go build
```

## Register the service

```shell
vim /etc/systemd/system/dispatch.service
```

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

Replace the RabbitMQ IP and start the service:

```shell
systemctl daemon-reload
systemctl enable dispatch
systemctl start dispatch
systemctl status dispatch
```

## Build and dependencies

Dispatch uses the Go toolchain and its source file `main.go`. The archive does not include a `go.mod` dependency file, so `go mod init dispatch` creates the Go module, `go mod tidy` resolves imports and writes the dependency files, and `go build` compiles the service into the `dispatch` executable that systemd runs.
