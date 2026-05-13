# USER_DOC

## What the stack provides
- **NGINX** reverse proxy with HTTPS termination.
- **WordPress + PHP-FPM** website (blog/CMS) served via FastCGI.
- **MariaDB** relational database for WordPress data.

## Start and stop
- Start (build + up): `make` (or `make all`) from [Inception](Inception/Makefile).
- Stop and remove containers: `make down`.
- Full cleanup (images + volumes): `make clean` or `make fclean` (removes persisted data).

## Access
- Website (frontend): `https://acarpent.42.fr` (domain must resolve to the host; see hosts entry below).
- Admin panel: `https://acarpent.42.fr/wp-admin`.

## Credentials
- Defaults are defined in [`srcs/.env`](Inception/srcs/.env) (admin/user credentials and DB settings).  
  Update this file before first `make`. Keep it private.

## Basic setup steps
1) Add hosts entry (if local):  
   `echo "127.0.0.1 acarpent.42.fr" | sudo tee -a /etc/hosts`
2) From `Inception`, run `make` to build and start.

## Verify services are running
- `docker-compose -f Inception/srcs/docker-compose.yml ps`
- Logs: `docker-compose -f Inception/srcs/docker-compose.yml logs -f`
- Check website loads at `https://acarpent.42.fr` (expect self-signed cert warning).

## Troubleshooting quick checks
- Database connection errors: ensure `mariadb` container is up and env values match in `.env`.
- Permissions on host data dirs: `sudo chown -R $(whoami) /home/$(whoami)/data/`.