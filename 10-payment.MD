# Payment

## Purpose

The Payment service coordinates payment requests. It calls Cart and User for order context, then publishes a completed-payment event to RabbitMQ.

## Prerequisites

- Cart is running on port `8080`.
- User is running on port `8080`.
- RabbitMQ is running and has the `roboshop` application user.
- TCP `8080` is allowed for frontend-to-Payment traffic.
- Private IP addresses for Cart, User, and RabbitMQ are recorded.

## Step 1: Install Python and build dependencies

```shell
dnf install python3 gcc python3-devel -y
python3 --version
pip3 --version
```

Python runs the application. `gcc` and `python3-devel` allow some Python packages to compile native extensions.

## Step 2: Create the service account

```shell
useradd --system --home /app --shell /sbin/nologin payment
mkdir /app
chown -R payment:payment /app
```

## Step 3: Download, extract, and install dependencies

```shell
curl -fL -o /tmp/payment.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/payment-v3.zip?raw=true
cd /app
unzip -o /tmp/payment.zip
pip3 install -r requirements.txt
chown -R payment:payment /app
```

`requirements.txt` lists Python packages and versions. pip installs them into the system Python environment.

## Step 4: Register the systemd service

```shell
vi /etc/systemd/system/payment.service
```

Enter:

```ini
[Unit]
Description=Payment Service

[Service]
User=root
WorkingDirectory=/app
Environment=CART_HOST=<CART-SERVER-IP>
Environment=CART_PORT=8080
Environment=USER_HOST=<USER-SERVER-IP>
Environment=USER_PORT=8080
Environment=AMQP_HOST=<RABBITMQ-SERVER-IP>
Environment=AMQP_USER=roboshop
Environment=AMQP_PASS=roboshop123
ExecStart=/usr/local/bin/uwsgi --ini payment.ini
ExecStop=/bin/kill -9 $MAINPID
SyslogIdentifier=payment

[Install]
WantedBy=multi-user.target
```

Replace all server placeholders. Do not include `http://` in host variables; they are hostnames or IP addresses.

The original unit runs as `root` for the lab. A production unit should run as a dedicated non-login account with minimal permissions.

## Step 5: Start and verify

```shell
systemctl daemon-reload
systemctl enable payment
systemctl start payment
systemctl status payment
netstat -lntp | grep 8080
```

Test local and dependency endpoints:

```shell
curl http://localhost:8080/health
curl http://<CART-SERVER-IP>:8080/health
curl http://<USER-SERVER-IP>:8080/health
```

RabbitMQ connectivity can be inspected on the broker:

```shell
rabbitmqctl list_users
rabbitmqctl list_queues
```

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| pip cannot install packages | network, gcc, Python headers | Confirm package repositories and `python3-devel` |
| Cart or User call fails | host and port variables | Verify both services and firewall paths |
| RabbitMQ authentication fails | `AMQP_USER`, `AMQP_PASS`, `AMQP_HOST` | Re-create `roboshop` and confirm permission and virtual host |
| uWSGI exits immediately | Payment unit and journal | Check `payment.ini` paths and `WorkingDirectory=/app` |

## Build and dependencies

Payment uses Python, pip, and uWSGI. pip reads `requirements.txt`. There is no compile step. uWSGI reads `payment.ini` and starts the application process.
