# Payment

The Payment service is written in Python and sends completed requests to RabbitMQ.

## Install Python

```shell
dnf install python3 gcc python3-devel -y
```

## Download the application

```shell
useradd --system --home /app --shell /sbin/nologin payment
mkdir /app
curl -fL -o /tmp/payment.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/payment-v3.zip?raw=true
cd /app
unzip -o /tmp/payment.zip
pip3 install -r requirements.txt
```

## Register the service

```shell
vi /etc/systemd/system/payment.service
```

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

Replace all IP placeholders:

```shell
systemctl daemon-reload
systemctl enable payment
systemctl start payment
systemctl status payment
```

## Build and dependencies

Payment uses Python, pip, and uWSGI. The `requirements.txt` file lists the Python dependencies; run `pip3 install -r requirements.txt` from `/app` to install them. There is no separate compile step: uWSGI starts the service using the settings in `payment.ini`.
