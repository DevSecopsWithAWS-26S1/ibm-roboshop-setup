# Roboshop Learning Labs

Roboshop is a microservices-based e-commerce lab that runs on Rocky Linux 9 or RHEL 9. This repository provides infrastructure-independent setup guides, application packages, and a repeatable deployment sequence for training environments.

## Architecture

This lab implements a microservices-based application. A production deployment should additionally isolate traffic entry, delivery, operations, and failure-handling concerns.

- **Delivery:** CI/CD builds, tests, and deploys versioned application artifacts.
- **Traffic:** DNS and a CDN deliver and accelerate public traffic.
- **Entry:** A load balancer distributes traffic; Nginx provides the reverse-proxy and static-content layer.
- **Services:** API-backed application services are independently deployed and scaled.
- **Data:** Databases and caches hold persistent and short-lived state.
- **Asynchronous work:** Queues decouple resource-intensive or long-running work from requests.
- **Search:** A full-text search service provides search capabilities where required.
- **Operations:** Centralized logs, metrics, dashboards, and alerts support monitoring and incident response.

```mermaid
flowchart LR
    developer["Developer"]
    cicd["CI/CD pipeline"]
    dns["DNS"]
    cdn["Content delivery network"]
    lb["Load balancer"]
    proxy["Nginx reverse proxy"]

    api["API services"]
    workers["Background workers"]
    search["Full-text search"]

    database["Databases"]
    cache["Distributed cache"]
    queue["Message queue"]

    monitoring["Metrics and logs"]
    alerts["Alerting"]

    developer -->|Commit and release| cicd
    cicd -->|Build and deploy| api
    cicd -->|Deploy static assets| cdn
    cicd -->|Deploy workers| workers

    dns --> cdn
    dns --> lb
    cdn --> proxy
    lb --> proxy
    proxy -->|HTTP APIs| api

    api --> database
    api --> cache
    api -->|Search requests| search
    api -->|Long-running jobs| queue
    queue --> workers

    api --> monitoring
    workers --> monitoring
    database --> monitoring
    monitoring --> alerts
```

The production pattern above is a reference target. This repository's current lab topology uses Nginx directly and replaces CDN, load balancing, CI/CD, search, centralized observability, and alerting with operator-managed or omitted components.

```mermaid
flowchart LR
    subgraph edge["Traffic entry"]
        browser["Browser"]
        nginx["Nginx<br/>Reverse proxy :80"]
    end

    subgraph apps["Application services"]
        catalogue["Catalogue<br/>Node.js :8080"]
        user["User<br/>Node.js :8080"]
        cart["Cart<br/>Node.js :8080"]
        shipping["Shipping<br/>Java :8080"]
        payment["Payment<br/>Python / uWSGI :8080"]
        dispatch["Dispatch<br/>Go consumer"]
    end

    subgraph data["Data and messaging"]
        mongodb["MongoDB<br/>Catalogues and users :27017"]
        redis["Redis<br/>Sessions and cache :6379"]
        mysql["MySQL<br/>Shipping data :3306"]
        rabbitmq["RabbitMQ<br/>AMQP broker :5672"]
    end

    browser -->|HTTP / API| nginx
    nginx -->|/api/catalogue| catalogue
    nginx -->|/api/user| user
    nginx -->|/api/cart| cart
    nginx -->|/api/shipping| shipping
    nginx -->|/api/payment| payment

    catalogue --> mongodb
    user --> mongodb
    user --> redis
    cart --> redis
    cart --> catalogue
    shipping --> cart
    shipping --> mysql
    payment --> cart
    payment --> user
    payment -->|Publish order event| rabbitmq
    dispatch -->|Consume order event| rabbitmq
```

The communication model is mostly synchronous HTTP between services, with RabbitMQ providing asynchronous payment-to-dispatch communication.

![Reference architecture export](roboshop.jpg)

## Component reference

| Tier | Component | Runtime | Responsibility | Default port |
|---|---|---|---|---|
| Presentation | Nginx | RHEL package | Static content and API reverse proxy | 80 |
| Application | Catalogue | Node.js 20 | Product catalogue | 8080 |
| Application | User | Node.js 20 | Registration and login | 8080 |
| Application | Cart | Node.js 20 | Shopping cart and Redis-backed state | 8080 |
| Application | Shipping | Java / Maven | Shipping cost calculation | 8080 |
| Application | Payment | Python / uWSGI | Payment orchestration | 8080 |
| Application | Dispatch | Go | RabbitMQ order consumer | - |
| Data | MongoDB | MongoDB 7 | Catalogue and user persistence | 27017 |
| Data | Redis | Redis 7 | Session state and cache | 6379 |
| Data | MySQL | MySQL | Shipping and location data | 3306 |
| Messaging | RabbitMQ | Erlang / RabbitMQ | Payment event messaging | 5672 |

## Production readiness map

The following component map is based on the production web-application patterns described in [10 Essential Components of a Production Web Application](https://bytebytego.com/guides/10-essential-components-of-a-production-web-application/).

| Production concern | Current lab implementation | Production recommendation |
|---|---|---|
| CI/CD | Manual package download and service setup | Automated build, test, image/package, and deployment pipeline |
| DNS | Direct IP or host entry | DNS with health-aware failover |
| Load balancing | None; one Nginx instance | DNS or a managed load balancer with multiple Nginx/application instances |
| CDN | None | CDN for static assets and regional content delivery |
| API services | Independent systemd services | Container or VM autoscaling, health checks, and private service discovery |
| Databases and cache | MongoDB, MySQL, and Redis | Managed or replicated stores with backups, encryption, and failover |
| Job queue | RabbitMQ | Durable queues with retry, dead-letter, and back-pressure policies |
| Search | Not implemented | Elasticsearch or an equivalent service when catalogue search is required |
| Monitoring | systemd and journal logs | Prometheus/Grafana or managed metrics, structured logs, and distributed tracing |
| Alerting | None | Pager or chat alerts based on service-level objectives and error budgets |

## Deployment topology

Use one Rocky Linux 9 or RHEL 9 virtual machine per component for a clear lab topology. Components may share a VM only for a local or resource-constrained training environment.

1. Deploy data and broker services first.
2. Deploy application services that consume data services.
3. Deploy Nginx last and configure it with the private IP addresses of the application services.

## Deployment order

1. [MongoDB](01-mongodb.MD)
2. [Redis](04-redis.MD)
3. [MySQL](07-mysql.MD)
4. [RabbitMQ](09-rabbitmq.MD)
5. [Catalogue](02-catalogue.MD)
6. [User](05-user.MD)
7. [Cart](06-cart.MD)
8. [Shipping](08-shipping.MD)
9. [Payment](10-payment.MD)
10. [Dispatch](11-dispatch.MD)
11. [Nginx frontend](03-frontend.MD)

## Verified service dependencies

| Service | Dependencies |
|---|---|
| Frontend | Catalogue, User, Cart, Shipping, Payment |
| Catalogue | MongoDB |
| User | MongoDB, Redis |
| Cart | Redis, Catalogue |
| Shipping | Cart, MySQL |
| Payment | Cart, User, RabbitMQ |
| Dispatch | RabbitMQ |

The dependency map is based on the environment variables and runtime calls in the application service code.

## Prerequisites

- Rocky Linux or RHEL 9
- Network access between component servers
- `root` or `sudo` access
- `dnf`, `curl`, and `unzip`
- Open the required application and database ports in the firewall

## Before you begin

- Record the private IP address of every server.
- Replace placeholders such as `<CART-SERVER-IP>` before starting a service.
- Do not use the sample passwords in a public or production environment.
- Confirm service status with `systemctl status <service-name>`.
- Review application logs with `journalctl -u <service-name> -f`.

## Downloads

Application archives are stored in this repository under [`downloads/`](downloads/). The setup guides download them directly from GitHub, so there is no dependency on an S3 bucket.
