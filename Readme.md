# Inception

*This project has been created as part of the 42 curriculum by acarpent.*

<p align="center">
  <img src="assets/inceptione.png" alt="Badge">
</p>

A Docker-based infrastructure project that sets up a complete WordPress environment with NGINX and MariaDB, all containerized and orchestrated using Docker Compose.

## Description

Inception is a system administration and DevOps project that demonstrates containerization concepts using Docker. The project creates a small infrastructure composed of different services, each running in its own dedicated container:

- **NGINX**: Web server with TLS encryption
- **WordPress + PHP-FPM**: Content management system
- **MariaDB**: Database management system

The infrastructure is designed following best practices, with services running in separate containers, using Docker networks for communication, and persistent volumes for data storage.

## Instructions

### Prerequisites

- Docker
- Docker Compose
- Make
- Root/sudo access (for volume creation)

### Installation & Execution

1. Clone the repository:
```sh
git clone <repository-url>
cd Inception
```

2. Configure environment variables:
   - Edit [`srcs/.env`](srcs/.env) with your desired configuration
   - Update `DOMAIN_NAME` to match your setup
   - Modify passwords and credentials as needed

3. Add domain to `/etc/hosts`:
```sh
echo "127.0.0.1 acarpent.42.fr" | sudo tee -a /etc/hosts
```

4. Build and start the infrastructure:
```sh
make
```

### Available Commands

- `make` or `make all`: Build images and start containers
- `make build`: Build Docker images and create volume directories
- `make up`: Start containers
- `make down`: Stop containers
- `make clean`: Stop containers and remove Docker cache
- `make fclean`: Complete cleanup including persistent data
- `make re`: Full rebuild (fclean + all)

### Accessing the Services

Once running, access WordPress at: `https://acarpent.42.fr`

Default credentials (as per [`.env`](srcs/.env)):
- Admin: `god` / `12345`
- User: `acarpent` / `12345`

## Project Architecture

### Container Structure

#### NGINX ([`srcs/requirements/nginx/`](srcs/requirements/nginx/))
- Base image: Debian Bookworm
- Listens on port 443 (HTTPS only)
- Self-signed SSL certificate generated at build time
- Acts as reverse proxy to WordPress/PHP-FPM
- Configuration: [`nginx.conf`](srcs/requirements/nginx/conf/nginx.conf)

#### WordPress ([`srcs/requirements/wordpress/`](srcs/requirements/wordpress/))
- Base image: Debian Bookworm
- PHP 8.2 with PHP-FPM
- WordPress 6.0 (French version)
- WP-CLI for automated configuration
- Listens on port 9000 (FastCGI)
- Auto-configuration script: [`auto_config.sh`](srcs/requirements/wordpress/tools/auto_config.sh)

#### MariaDB ([`srcs/requirements/mariadb/`](srcs/requirements/mariadb/))
- Base image: Debian Bookworm
- MariaDB server
- Listens on port 3306
- Initialization script: [`mariadb.sh`](srcs/requirements/mariadb/tools/mariadb.sh)
- Configuration: [`50-server.conf`](srcs/requirements/mariadb/conf/50-server.conf)

### Docker Concepts

#### Virtual Machines vs Docker

| Aspect | Virtual Machines | Docker Containers |
|--------|-----------------|-------------------|
| **Virtualization** | Hardware-level (hypervisor) | OS-level (kernel) |
| **Size** | GB (full OS) | MB (app + dependencies) |
| **Startup Time** | Minutes | Seconds |
| **Resource Usage** | High overhead | Minimal overhead |
| **Isolation** | Complete isolation | Process isolation |
| **Use Case** | Multiple OS, high security | Microservices, scalability |

**Design Choice**: Docker was chosen for this project because:
- Lighter resource footprint
- Faster deployment and iteration
- Better suited for microservices architecture
- Easier reproducibility across environments

#### Secrets vs Environment Variables

| Aspect | Environment Variables | Docker Secrets |
|--------|----------------------|----------------|
| **Storage** | Plain text in containers | Encrypted at rest |
| **Visibility** | `docker inspect` shows them | Only available in container filesystem |
| **Rotation** | Requires container restart | Can be updated without restart |
| **Security** | Lower (visible in process list) | Higher (mounted as tmpfs) |

**Design Choice**: This project uses environment variables via [`.env`](srcs/.env) file because:
- Simpler implementation for educational purposes
- Sufficient for local development environment
- The [`mariadb.sh`](srcs/requirements/mariadb/tools/mariadb.sh) script includes support for Docker secrets (for production scenarios)

#### Docker Network vs Host Network

| Aspect | Docker Network | Host Network |
|--------|---------------|--------------|
| **Isolation** | Network isolated | Shares host network stack |
| **Port Mapping** | Required | Direct access to host ports |
| **Security** | Better (isolated) | Lower (exposed to host) |
| **DNS** | Container name resolution | Manual configuration |

**Design Choice**: Custom Docker network (`inception`) is used because:
- Services can communicate using container names (e.g., `mariadb:3306`)
- Better security through network isolation
- Controlled port exposure (only NGINX port 443 is exposed)

#### Docker Volumes vs Bind Mounts

| Aspect | Docker Volumes | Bind Mounts |
|--------|---------------|-------------|
| **Management** | Managed by Docker | Direct host path |
| **Portability** | More portable | Tied to host filesystem |
| **Permissions** | Docker handles | Host permissions apply |
| **Backup** | Easier with Docker tools | Standard filesystem tools |

**Design Choice**: Bind mounts are used (as per [`docker-compose.yml`](srcs/docker-compose.yml)) because:
- Explicit data location (`/home/acarpent/data/`)
- Easier access for backup and inspection
- Project requirement to store data in specific host paths
- Better control over data persistence

### Data Flow

1. Client connects to NGINX on port 443 (HTTPS)
2. NGINX forwards PHP requests to WordPress container via FastCGI (port 9000)
3. WordPress communicates with MariaDB on port 3306
4. All services communicate through the `inception` network
5. Data persists in bind-mounted volumes

## Resources

### Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [WordPress CLI Documentation](https://wp-cli.org/)
- [MariaDB Documentation](https://mariadb.com/kb/en/documentation/)

### Tutorials
- [Docker for Beginners](https://docker-curriculum.com/)
- [Docker Networking Guide](https://docs.docker.com/network/)
- [PHP-FPM Configuration](https://www.php.net/manual/en/install.fpm.php)

### AI Usage

AI (GitHub Copilot) was used for:
- **Script optimization**: Improving the error handling in [`mariadb.sh`](srcs/requirements/mariadb/tools/mariadb.sh) and [`auto_config.sh`](srcs/requirements/wordpress/tools/auto_config.sh)
- **Configuration suggestions**: NGINX and PHP-FPM configuration parameters
- **Documentation**: Generating initial README structure and Docker concept comparisons
- **Debugging**: Troubleshooting container networking and volume permission issues

AI was **not** used for:
- Core architectural decisions
- Dockerfile construction
- Docker Compose orchestration design
- Security considerations (SSL, passwords, network isolation)

## Technical Choices

### Security
- TLS 1.2/1.3 only (configured in [`nginx.conf`](srcs/requirements/nginx/conf/nginx.conf))
- MariaDB bound to Docker network only (not exposed to host)
- Separate unprivileged users for each service
- Environment variables for sensitive data (ready for secrets migration)

### Performance
- PHP-FPM dynamic process manager (configured in [`www.conf`](srcs/requirements/wordpress/conf/www.conf))
- NGINX as reverse proxy for static file serving
- Persistent volumes for database and WordPress files

### Maintainability
- Single source of truth for configuration ([`.env`](srcs/.env))
- Automated setup scripts
- Idempotent initialization (safe to restart)
- Clear separation of concerns (one service per container)

## Troubleshooting

### Containers won't start
```sh
docker-compose -f srcs/docker-compose.yml logs
```

### Permission issues
```sh
sudo chown -R $(whoami) /home/$(whoami)/data/
```

### WordPress shows database connection error
- Check MariaDB is running: `docker ps`
- Verify environment variables in [`.env`](srcs/.env)
- Check logs: `docker logs mariadb`

### SSL certificate errors
- Browser will show warning for self-signed certificate (this is expected)
- Add exception in browser to proceed

## License

This project is part of the 42 School curriculum and is intended for educational purposes.