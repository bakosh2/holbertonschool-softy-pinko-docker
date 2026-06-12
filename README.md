# Holberton School — Softy Pinko Docker

A progressive Docker project that walks through containerization concepts step by step — from a simple "Hello, World!" container to a fully orchestrated multi-service application with load balancing and scaling.

---

## Project Structure

```
holbertonschool-softy-pinko-docker/
├── task0/     Simple Ubuntu container
├── task1/     Flask API back-end container
├── task2/     Separate front-end and back-end containers
├── task3/     Front-end served via Nginx
├── task4/     Multi-container setup with Docker Compose
├── task5/     Reverse proxy with Nginx
└── task6/     Horizontal scaling with multiple API servers
```

---

## Tasks

### Task 0 — Hello, World!
> **Concepts:** Docker basics, Ubuntu base image, running containers

Build a simple Ubuntu-based Docker image that prints `Hello, World!` to the console.

```bash
cd task0
docker build -t softy-pinko:task0 .
docker run softy-pinko:task0
```

---

### Task 1 — Back-End API
> **Concepts:** Python, Flask, containerizing a web server

Create a Flask REST API served from inside a Docker container on port **5252**.

```bash
cd task1
docker build -t softy-pinko-back-end:task1 .
docker run -p 5252:5252 softy-pinko-back-end:task1
```

Test:
```bash
curl http://localhost:5252
```

---

### Task 2 — Front-End Container
> **Concepts:** Multi-container architecture, static file serving

Add a front-end container serving the Softy Pinko static website alongside the back-end container.

```bash
# Back-end
cd task2/back-end
docker build -t softy-pinko-back-end:task2 .
docker run -p 5252:5252 softy-pinko-back-end:task2

# Front-end
cd task2/front-end
docker build -t softy-pinko-front-end:task2 .
docker run -p 9000:9000 softy-pinko-front-end:task2
```

---

### Task 3 — Nginx Front-End
> **Concepts:** Nginx, static file serving, custom configuration

Serve the front-end through an Nginx web server instead of a basic HTTP server.

```bash
cd task3/front-end
docker build -t softy-pinko-front-end:task3 .
docker run -p 9000:9000 softy-pinko-front-end:task3
```

---

### Task 4 — Docker Compose
> **Concepts:** Docker Compose, multi-container orchestration

Orchestrate both the back-end and front-end containers using a single `docker-compose.yml` file.

```bash
cd task4
docker-compose up
```

| Service | Port |
|---------|------|
| Back-end (Flask API) | `5252` |
| Front-end (Nginx) | `9000` |

---

### Task 5 — Reverse Proxy
> **Concepts:** Nginx reverse proxy, single entry point, internal networking

Add an Nginx reverse proxy that acts as the single entry point for all traffic — routing requests to the appropriate service internally.

```bash
cd task5
docker-compose up
```

| Entry Point | Routes To |
|-------------|-----------|
| `localhost:80/` | Front-end |
| `localhost:80/api` | Back-end API |

---

### Task 6 — Horizontal Scaling
> **Concepts:** Load balancing, scaling, multiple API instances

Scale the back-end to run **2 instances** simultaneously, with Nginx load-balancing requests across them.

```bash
cd task6
docker-compose up --scale back-end=2
```

| Service | Instances |
|---------|-----------|
| Front-end | 1 |
| Back-end (Flask API) | 2 (scaled) |
| Proxy (Nginx) | 1 |

---

## Requirements

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed

---

## Author

**Ebtihal Alomari** — Holberton School
