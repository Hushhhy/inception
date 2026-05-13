# DEV_DOC

## Prerequisites
- Docker + Docker Compose, Make, sudo/root for creating host volumes.
- Linux (tested on Debian/Ubuntu via dev container).
- Ensure `acarpent.42.fr` resolves to your host (edit `/etc/hosts` for local runs).

## Initial setup
1) Copy and adjust environment variables in [`srcs/.env`](Inception/srcs/.env).  
   - Set `DOMAIN_NAME`, DB credentials, WP admin/user credentials.  
   - Keep secrets out of VCS.
2) From `Inception`, build and start:
   - `make` (build images, create volumes, start containers)
   - Or separate: `make up` (after build), `make down`, `make clean`, `make fclean`, `make re`.

## Build & launch commands (Makefile targets)
- `make` / `make all`: build + up.
- `make up`: start (after build).
- `make down`: stop containers, keep volumes.
- `make clean`: stop, remove cache/images.
- `make fclean`: clean + delete host volumes at `~/data/mysql` and `~/data/wordpress`.
- `make re`: rebuild from scratch.

## Docker Compose direct usage
- Compose file: [`srcs/docker-compose.yml`](Inception/srcs/docker-compose.yml).
- Examples:
  - `docker-compose -f Inception/srcs/docker-compose.yml ps`
  - `docker-compose -f Inception/srcs/docker-compose.yml logs -f`
  - `docker-compose -f Inception/srcs/docker-compose.yml exec wordpress sh`

## Containers & data locations
- **NGINX**: TLS termination, serves WordPress via FastCGI.
- **WordPress (php-fpm)**: entry scripts at [`srcs/requirements/wordpress/tools/script.sh`](Inception/srcs/requirements/wordpress/tools/script.sh) and auto-config at [`conf/auto_config.sh`](Inception/srcs/requirements/wordpress/conf/auto_config.sh).
- **MariaDB**: init script [`tools/create_db.sh`](Inception/srcs/requirements/mariadb/tools/create_db.sh), config [`conf/my.cnf`](Inception/srcs/requirements/mariadb/conf/my.cnf).

### Persistent data (bind mounts)
- Database: `~/data/mysql`
- WordPress files: `~/data/wordpress`
(Defined in `docker-compose.yml`; removed by `make fclean`.)

## Secrets & configuration
- Primary source: [`srcs/.env`](Inception/srcs/.env). Do not commit sensitive values.
- Supports Docker secrets for production (see comments in scripts such as `mariadb.sh` if present).

## Service health checks
- `docker-compose -f Inception/srcs/docker-compose.yml ps`
- `docker-compose -f Inception/srcs/docker-compose.yml logs mariadb`
- `curl -k https://acarpent.42.fr` (expect HTML; `-k` for self-signed).

## Common dev tasks
- Rebuild after code/config change: `make re`
- Inspect a container: `docker-compose -f Inception/srcs/docker-compose.yml exec mariadb sh`
- Tail WP/PHP-FPM logs: `docker-compose -f Inception/srcs/docker-compose.yml logs -f wordpress`