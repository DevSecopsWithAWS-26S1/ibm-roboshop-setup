# Frontend

Nginx serves the web interface and sends API requests to the application services.

## Install and start Nginx

```shell
dnf module disable nginx -y
dnf module enable nginx:1.24 -y
dnf install nginx -y
systemctl enable nginx
systemctl start nginx
```

Open `http://<FRONTEND-SERVER-IP>` in a browser and confirm the default Nginx page appears.

## Install the web application

```shell
rm -rf /usr/share/nginx/html/*
curl -fL -o /tmp/frontend.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/frontend-v3.zip?raw=true
cd /usr/share/nginx/html
unzip -o /tmp/frontend.zip
```

## Configure API routes

```shell
vim /etc/nginx/nginx.conf
```

Use this configuration:

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    sendfile on;

    server {
        listen 80;
        listen [::]:80;
        server_name _;
        root /usr/share/nginx/html;

        location /images/ {
            expires 5s;
            try_files $uri /images/placeholder.jpg;
        }

        location /api/catalogue/ { proxy_pass http://<CATALOGUE-SERVER-IP>:8080/; }
        location /api/user/ { proxy_pass http://<USER-SERVER-IP>:8080/; }
        location /api/cart/ { proxy_pass http://<CART-SERVER-IP>:8080/; }
        location /api/shipping/ { proxy_pass http://<SHIPPING-SERVER-IP>:8080/; }
        location /api/payment/ { proxy_pass http://<PAYMENT-SERVER-IP>:8080/; }

        location /health {
            stub_status on;
        }
    }
}
```

Replace each placeholder with the matching server IP, then reload Nginx:

```shell
nginx -t
systemctl restart nginx
systemctl status nginx
```
