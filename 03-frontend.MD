# Frontend

## Purpose

Nginx serves the static RoboShop website and acts as a reverse proxy for API requests. A browser downloads HTML, CSS, and JavaScript from Nginx. When the page calls `/api/catalogue/`, `/api/cart/`, or another API path, Nginx forwards the request to the matching application server.

## Prerequisites

Complete these services before configuring the frontend:

- Catalogue, User, Cart, Shipping, and Payment are running on port `8080`.
- Private IP addresses for all five application servers are recorded.
- TCP `80` is allowed for browser users.
- Root or `sudo` access is available on the frontend server.

## Step 1: Install Nginx

```shell
dnf module disable nginx -y
dnf module enable nginx:1.24 -y
dnf install nginx -y
nginx -v
```

The module commands select the lab Nginx version. DNF installs the executable, default configuration directories, and systemd unit.

## Step 2: Enable and start Nginx

```shell
systemctl enable nginx
systemctl start nginx
systemctl status nginx
```

Open `http://<FRONTEND-SERVER-IP>` from a browser. The default Nginx welcome page confirms that package installation and TCP port 80 work.

## Step 3: Remove the default web content

```shell
rm -rf /usr/share/nginx/html/*
```

This removes old files from the Nginx document root. Confirm no unrelated website is stored there before running the command.

## Step 4: Download and extract the web application

```shell
curl -fL -o /tmp/frontend.zip \
  https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup/blob/master/downloads/frontend-v3.zip?raw=true
cd /usr/share/nginx/html
unzip -o /tmp/frontend.zip
ls -l
```

The archive should contain `index.html`, CSS and JavaScript directories, and other static assets.

There is no application build step. Nginx serves these files directly.

## Step 5: Configure API reverse-proxy routes

Open the main configuration:

```shell
vi /etc/nginx/nginx.conf
```

Replace it with:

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
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    types_hash_max_size 4096;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    include /etc/nginx/conf.d/*.conf;

    server {
        listen 80;
        listen [::]:80;
        server_name _;
        root /usr/share/nginx/html;

        include /etc/nginx/default.d/*.conf;

        location / {
            try_files $uri $uri/ /index.html;
        }

        location /images/ {
            expires 5s;
            try_files $uri /images/placeholder.png;
        }

        error_page 404 /404.html;
        location = /404.html {
            internal;
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
            internal;
        }

        location /api/catalogue/ {
            proxy_pass http://<CATALOGUE-SERVER-IP>:8080/;
        }

        location /api/user/ {
            proxy_pass http://<USER-SERVER-IP>:8080/;
        }

        location /api/cart/ {
            proxy_pass http://<CART-SERVER-IP>:8080/;
        }

        location /api/shipping/ {
            proxy_pass http://<SHIPPING-SERVER-IP>:8080/;
        }

        location /api/payment/ {
            proxy_pass http://<PAYMENT-SERVER-IP>:8080/;
        }

        location /health {
            stub_status on;
            access_log off;
        }
    }
}
```

Replace every placeholder with the matching private IP. For example:

```nginx
proxy_pass http://10.0.1.21:8080/;
```

The trailing `/` in `proxy_pass` removes the `/api/catalogue/` prefix. For example, `/api/catalogue/products` is forwarded to the Catalogue server as `/products`.

The archive includes `404.html` and `50x.html` at its root. The `error_page` directives use these files for not-found errors and server/upstream errors. The exact-match locations are marked `internal` so visitors cannot request the error templates directly.

The image fallback uses `/images/placeholder.png`, which is the filename included in `frontend-v3.zip`.

## Step 6: Validate and reload Nginx

```shell
nginx -t
systemctl restart nginx
systemctl status nginx
```

`nginx -t` validates syntax and reports configuration file errors before a restart. Do not reload if this command fails.

## Step 7: Allow outbound connections with SELinux

RHEL and Rocky Linux may enforce SELinux on Nginx. Check:

```shell
getsebool httpd_can_network_connect
```

If the result is `httpd_can_network_connect --> off`, enable it persistently:

```shell
setsebool -P httpd_can_network_connect 1
```

`-P` writes the policy change so it survives reboot. `1` enables outbound network connections by the HTTP service.

Verify:

```shell
getsebool httpd_can_network_connect
```

## Step 8: Test the frontend and APIs

Test Nginx locally:

```shell
curl http://localhost/
curl http://localhost/health
curl http://localhost/api/catalogue/products
```

Also test each backend through Nginx:

```shell
curl http://localhost/api/user/health
curl http://localhost/api/cart/health
curl http://localhost/api/shipping/health
curl http://localhost/api/payment/health
```

Use the browser to open `http://<FRONTEND-SERVER-IP>` and complete:

1. product loading;
2. login or registration;
3. add a cart item;
4. shipping calculation;
5. payment submission.

## Troubleshooting

| Problem | Where to look | Common action |
|---|---|---|
| Browser cannot reach frontend | port 80 and frontend firewall | Open TCP 80 and verify `systemctl status nginx` |
| Default page remains | `/usr/share/nginx/html` | Confirm the archive was extracted and `index.html` exists |
| API returns `502 Bad Gateway` | `/var/log/nginx/error.log` | Verify backend IP, port 8080, firewall, and service status |
| API is blocked with SELinux enabled | `getsebool httpd_can_network_connect` | Enable the boolean with `-P` |
| Configuration reload fails | `nginx -t` | Correct the exact line reported by Nginx |
| Placeholder text is still in the config | `/etc/nginx/nginx.conf` | Replace all `<...-SERVER-IP>` values and reload |
