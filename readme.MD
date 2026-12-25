# RoboShop

## Purpose of this lab

RoboShop is a training application made from several small services. It resembles a real online shop, but each capability is intentionally deployed separately:

- the **frontend** presents the website;
- the **application services** implement catalogue, login, cart, shipping, payment, and dispatch functions;
- the **data services** store or transport the information used by those applications.

This course uses Rocky Linux 9 or RHEL 9 servers. By the end of the lab, students will be able to install Linux packages, manage systemd services, configure network connections, load seed data, and verify communication between components.

## Learning objectives

After completing the lab, you should be able to:

1. explain why a distributed application is divided into services;
2. identify dependencies before starting deployment;
3. replace lab placeholders with real private IP addresses;
4. install and configure Linux packages;
5. create system users and systemd unit files;
6. build or prepare application archives;
7. start, enable, inspect, and stop services;
8. distinguish application, network, database, and systemd problems;
9. verify the complete application through a browser.

## What to prepare

Use one server for each component for the clearest lab topology. In a shared environment, use private IP addresses rather than public IPs.

| Component | Recommended server name | Port |
|---|---|---:|
| Frontend | `frontend` | 80/TCP |
| Catalogue | `catalogue` | 8080/TCP |
| User | `user` | 8080/TCP |
| Cart | `cart` | 8080/TCP |
| Shipping | `shipping` | 8080/TCP |
| Payment | `payment` | 8080/TCP |
| MongoDB | `mongodb` | 27017/TCP |
| Redis | `redis` | 6379/TCP |
| MySQL | `mysql` | 3306/TCP |
| RabbitMQ | `rabbitmq` | 5672/TCP |

Before starting, record the private IP address of each server:

```text
frontend:
catalogue:
user:
cart:
shipping:
payment:
mongodb:
redis:
mysql:
rabbitmq:
```

Throughout the guides, replace placeholders such as `<MONGODB-SERVER-IP>` with the actual private IP. Do not place angle brackets in a live configuration. For example:

```text
<MONGODB-SERVER-IP>  becomes  10.0.1.20
```

## Architecture

The browser connects to Nginx on the frontend. Nginx serves static files and forwards `/api` requests to the relevant application service. Data services store data or pass asynchronous messages between applications.

```mermaid
flowchart LR
    browser["Browser"]
    nginx["Nginx frontend :80"]

    subgraph applications["Application services"]
        catalogue["Catalogue<br/>Node.js :8080"]
        user["User<br/>Node.js :8080"]
        cart["Cart<br/>Node.js :8080"]
        shipping["Shipping<br/>Java :8080"]
        payment["Payment<br/>Python / uWSGI :8080"]
        dispatch["Dispatch<br/>Go worker"]
    end

    subgraph data["Data services"]
        mongodb["MongoDB :27017"]
        redis["Redis :6379"]
        mysql["MySQL :3306"]
        rabbitmq["RabbitMQ :5672"]
    end

    browser --> nginx
    nginx --> catalogue
    nginx --> user
    nginx --> cart
    nginx --> shipping
    nginx --> payment
    catalogue --> mongodb
    user --> mongodb
    user --> redis
    cart --> redis
    cart --> catalogue
    shipping --> cart
    shipping --> mysql
    payment --> cart
    payment --> user
    payment -->|Publish payment event| rabbitmq
    dispatch -->|Consume order event| rabbitmq
```

The diagram below is the repository's RoboShop architecture reference:

![RoboShop architecture](roboshop.jpg)

## Services and servers

Each row describes the job of the service running on that server. In a lab deployment, use one server per component and replace the placeholders in the setup guides with the servers' private IP addresses.

| Server / service | Language or technology | What it does |
|---|---|---|
| Frontend | HTML, CSS, JavaScript, Nginx | Serves the shop website and routes `/api` requests to the application services. |
| Catalogue | Node.js | Returns product information stored in MongoDB. |
| User | Node.js | Handles customer registration and login, using MongoDB and Redis. |
| Cart | Node.js | Stores active shopping carts in Redis and gets product details from Catalogue. |
| Shipping | Java | Calculates shipping costs using Cart and shipping data in MySQL. |
| Payment | Python, uWSGI | Coordinates payment requests and publishes completed payment events to RabbitMQ. |
| Dispatch | Go | Runs as a background worker and consumes order events from RabbitMQ. |
| MongoDB | MongoDB server | Stores catalogue and user documents. |
| Redis | Redis server | Provides fast in-memory storage for cart and user session data. |
| MySQL | MySQL server | Stores shipping, city, and country data. |
| RabbitMQ | RabbitMQ message broker | Queues payment events so Dispatch can process them asynchronously. |

### Development languages in one line

- **HTML** describes the structure and content of the frontend pages.
- **CSS** controls the visual styling and layout of those pages.
- **JavaScript** adds browser interactions and also runs the Catalogue, User, and Cart services on Node.js.
- **Java** is a compiled, JVM-based language used here for the Shipping service.
- **Python** is an interpreted language used here for the Payment service.
- **Go** is a compiled language used here for the Dispatch worker.
- **Erlang** is the language used to implement RabbitMQ; RoboShop services communicate with it through the message-broker protocol rather than Erlang code.

## Service dependencies

| Service | Depends on |
|---|---|
| Frontend | Catalogue, User, Cart, Shipping, Payment |
| Catalogue | MongoDB |
| User | MongoDB, Redis |
| Cart | Redis, Catalogue |
| Shipping | Cart, MySQL |
| Payment | Cart, User, RabbitMQ |
| Dispatch | RabbitMQ |

## Deployment order

The order matters because a service should not start before an addressable dependency is ready.

1. Prepare MongoDB, Redis, MySQL, and RabbitMQ.
2. Install application services that depend on the data services.
3. Install the frontend last so that browser traffic can reach every backend dependency.
4. Use the browser to test the complete application.

Perform the steps in this sequence:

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
11. [Frontend](03-frontend.MD)

## How to read each guide

Every component guide follows the same teaching pattern:

1. **Purpose** — why the component is needed.
2. **Prerequisites** — access, network, and earlier components required.
3. **Installation** — the package or application setup.
4. **Configuration** — environment variables or server settings.
5. **Startup** — systemd commands and service enablement.
6. **Verification** — commands that prove the component is working.
7. **Troubleshooting** — the most common reasons for failure.

The same service can use the following concepts in different guides:

- **Package installation** adds software supplied by Linux repositories.
- **Configuration** tells software how to behave and which other server to use.
- **A system user** runs a service without a login shell.
- **systemd** starts services, restarts them automatically, and records their status.
- **A build** compiles or packages source code. Node.js and Python services need dependency installation rather than compilation.
- **Port 8080** is an application API port. It is not the same as HTTP port 80.

## Requirements and setup notes

- Use Rocky Linux 9 or RHEL 9 servers with network access to one another.
- Have root or `sudo` access, and install the tools listed in each component guide.
- Port-check commands in these guides use `netstat`. If it is not installed, add the `net-tools` package with `dnf install net-tools -y`.
- Allow the required ports between the relevant servers: HTTP 80, application APIs 8080, MongoDB 27017, Redis 6379, MySQL 3306, and RabbitMQ AMQP 5672.
- Record each server's private IP and replace the matching `<...-SERVER-IP>` placeholders in the guides.
- The example RabbitMQ and MySQL credentials in the guides are for lab use only; change them before using a shared environment.
- The application archives are in [`downloads/`](downloads/); the setup guides download the corresponding archive directly from the repository.

## Application build and dependency files

The source archives contain the dependency files listed below. Run the commands from the extracted application directory. npm and pip install runtime dependencies; Go compiles an executable, while Maven packages the Java service as a JAR.

| Service | Tool and dependency file | Build / preparation |
|---|---|---|
| Catalogue | npm reads `package.json`. | Run `npm install` to install Node.js packages, then start `server.js` with Node.js. |
| User | npm reads `package.json`. | Run `npm install` to install Node.js packages, then start `server.js` with Node.js. |
| Cart | npm reads `package.json`. | Run `npm install` to install Node.js packages, then start `server.js` with Node.js. |
| Shipping | Maven reads `pom.xml` for project settings and Java dependencies. | Run `mvn clean package`; Maven compiles the service and creates `target/shipping-1.0.jar`, which runs with Java. |
| Payment | pip reads `requirements.txt` for Python packages. | Run `pip3 install -r requirements.txt`; uWSGI starts the service using `payment.ini`. There is no separate compile step. |
| Dispatch | Go uses `main.go` and its imported packages; the archive does not include `go.mod`. | Run `go mod init dispatch` to create the module file, resolve the imports with `go mod tidy`, then run `go build` to create the `dispatch` executable. |
| Frontend | Static HTML, CSS, JavaScript, and image files; no package manifest or build tool is included. | No compile step is needed; extract the archive into Nginx's web root as shown in the [Frontend guide](03-frontend.MD). |

These are application preparation/build steps, not deployment commands; service configuration and startup are covered in each linked setup guide.
