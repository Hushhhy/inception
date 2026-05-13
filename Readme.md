# Inception

*This project has been created as part of the 42 curriculum by acarpent.*

<p align="center">
  <img src="assets/badge.png" alt="Badge">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Platform-Docker-blue" alt="Platform">
</p>

---

## 📋 Description

Inception is a Docker infrastructure project that demonstrates system administration and container orchestration skills. The stack is composed of three dedicated services:

- **NGINX**: HTTPS reverse proxy serving TLS traffic on port `443`
- **WordPress + PHP-FPM**: CMS application running in a dedicated container
- **MariaDB**: Database service running in a dedicated container

The goal is to build each service from scratch using Dockerfiles, connect them on a Docker bridge network, and persist data with Docker volumes mounted to host directories.

## 🛠️ Instructions

### Prerequisites

- Docker
- Docker Compose
- Make
- Root/sudo access for local volume directory creation

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd Inception
```

2. Create and configure `srcs/.env` with your environment values.
   - The project expects a `DOMAIN_NAME` entry and database credentials.
   - Do not commit sensitive values to Git.

3. Add the local hostname to `/etc/hosts`:
```bash
echo "127.0.0.1 acarpent.42.fr" | sudo tee -a /etc/hosts
```

4. Build and launch the stack:
```bash
make
```

### Available commands

- `make` or `make all` : Initialize volumes and start containers
- `make down` : Stop containers and remove the network
- `make re` : Rebuild the full stack from scratch
- `make clean` : Stop containers and remove images
- `make fclean` : Remove containers, images, and host volume data
- `make logs` : Follow service logs

### Access

Open the site in a browser at:

`https://acarpent.42.fr`

> If you reuse this repository, replace `acarpent` with your own 42 login.

## 📦 Project architecture

### Services

#### `nginx`
- Build context: `srcs/requirements/nginx`
- Base image: `debian:bookworm`
- Exposes: `443` only
- Uses TLS certificates generated at build time
- Acts as the only public entry point to the stack

#### `wordpress`
- Build context: `srcs/requirements/wordpress`
- Base image: `debian:bookworm`
- Runs PHP-FPM to serve WordPress
- Connects to MariaDB over the Docker network

#### `mariadb`
- Build context: `srcs/requirements/mariadb`
- Base image: `debian:bookworm`
- Stores data in a Docker-managed named volume
- Initializes the database at startup

### Persistent data

The stack uses named volumes with bind-mounted host directories:

- Host path: `/home/acarpent/data/mysql`
- Host path: `/home/acarpent/data/wordpress`

This keeps database and WordPress data persistent even when containers are recreated.

### Network

All services are connected through a dedicated Docker bridge network named `inception`. Only the NGINX container is exposed to the host, which limits service exposure and improves isolation.

## 📚 Technical choices

### Virtual Machines vs Docker

Docker is used instead of a full VM because it provides:
- faster startup times
- lower resource overhead
- easier service isolation
- simplified dependency management

A VM would be heavier and unnecessary for this multi-container web stack.

### Secrets vs Environment Variables

Environment variables are used via `srcs/.env` for local configuration and reproducibility.

- `ENV` values are easy to manage for local development
- secrets should still be kept out of Git
- Docker secrets are the preferred production option

### Docker Network vs Host Network

A custom Docker network is used because it provides:
- service name resolution
- isolated communication between containers
- restricted external exposure

Using host networking would expose all service ports directly on the host and reduce isolation.

### Docker Volumes vs Bind Mounts

This project uses Docker named volumes with host bind paths to satisfy the requirement of storing data in `/home/acarpent/data`.

- Named volumes are managed by Docker
- Host bind paths give explicit storage locations
- This keeps data persistent and accessible on the host filesystem

## 📁 Project structure

```
Inception/
├── Makefile
├── Readme.md
├── DEV_DOC.md
├── USER_DOC.md
├── assets/
│   └── inceptione.png
└── srcs/
    ├── docker-compose.yml
    └── requirements/
        ├── mariadb/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        ├── nginx/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        └── wordpress/
            ├── Dockerfile
            ├── conf/
            └── tools/
```

## 🔐 Resources

- [Docker Docs](https://docs.docker.com/)
- [Docker Compose Docs](https://docs.docker.com/compose/)
- [NGINX Docs](https://nginx.org/en/docs/)
- [MariaDB Docs](https://mariadb.com/kb/en/documentation/)
- [WordPress Docs](https://wordpress.org/support/)

## 🤖 AI usage

AI was used only for README structure, wording, and project documentation guidance.

AI was not used to build the Docker images, write the service Dockerfiles, or configure the stack logic.

---

*Last updated: May 2026*
