# Developer documentation

## 1. Set up the environment from scratch

### Prerequisites

- A Linux virtual machine (Debian or Ubuntu recommended).
- Docker Engine and the Docker Compose plugin (`docker compose version` must work).
- `make`, `git`, and `openssl` (optional, for testing TLS).
- Your user in the `docker` group (`sudo usermod -aG docker $USER`, then log in again), or run the commands with `sudo`.
- `/etc/hosts` entry: `127.0.0.1 crmorale.42.fr`.

### Project layout

```
.
├── .gitignore                   # ignores secrets/*.txt and srcs/.env
├── Makefile
├── README.md
├── USER_DOC.md
├── DEV_DOC.md
├── secrets/
│   ├── credentials.txt          # NOT tracked by git (created from the template)
│   ├── credentials.txt.example
│   ├── db_password.txt          # NOT tracked by git
│   ├── db_password.txt.example
│   ├── db_root_password.txt     # NOT tracked by git
│   └── db_root_password.txt.example
└── srcs/
    ├── .env                     # NOT tracked by git (created from the template)
    ├── .env.example             # non-secret configuration template
    ├── docker-compose.yml
    └── requirements/
        ├── mariadb/   { Dockerfile, conf/50-server.cnf, tools/init.sh }
        ├── wordpress/ { Dockerfile, conf/www.conf,      tools/init.sh }
        └── nginx/     { Dockerfile, conf/inception.conf, tools/init.sh }
```

### Configuration files

**`srcs/.env`**: non-confidential settings, read by the Makefile and by Compose, and passed into the three containers (`env_file`). It is not tracked by git; create it from the template:

```sh
cp srcs/.env.example srcs/.env
```

Without this file, `make` stops immediately, because the Makefile starts with `include srcs/.env`.

| Variable | Used by | Meaning |
|---|---|---|
| `LOGIN` | Makefile, compose | 42 login; builds `/home/$LOGIN/data` |
| `DOMAIN_NAME` | nginx, wordpress | Site domain (`crmorale.42.fr`) |
| `MYSQL_DATABASE`, `MYSQL_USER` | mariadb, wordpress | Database and user created for WordPress |
| `MYSQL_HOST` | wordpress | Host name of the database service (`mariadb`) |
| `WP_TITLE` | wordpress | Site title |
| `WP_ADMIN_USER`, `WP_ADMIN_EMAIL` | wordpress | Administrator account. The name must not contain "admin" |
| `WP_USER`, `WP_USER_EMAIL` | wordpress | Second account (role: author) |

**`secrets/`**: the three password files are not tracked by git. Create them from the templates, then replace `cambia_esto` with real passwords:

```sh
cp secrets/db_password.txt.example secrets/db_password.txt
cp secrets/db_root_password.txt.example secrets/db_root_password.txt
cp secrets/credentials.txt.example secrets/credentials.txt
nano secrets/db_password.txt secrets/db_root_password.txt secrets/credentials.txt
```

Or write them directly:

```sh
printf '%s' 'a-strong-db-password'  > secrets/db_password.txt
printf '%s' 'a-strong-root-password' > secrets/db_root_password.txt
printf 'WP_ADMIN_PASSWORD=%s\nWP_USER_PASSWORD=%s\n' 'admin-pass' 'user-pass' > secrets/credentials.txt
```

Use letters and digits only: the passwords are inserted into SQL and shell commands, where quotes, `$` or backslashes would break them. The Makefile refuses to start if a file is missing or empty. Set the passwords before the first `make`: they are applied only when the database and the site are created (see section 4).

Compose mounts them read-only at `/run/secrets/<name>` in the containers that declare them: `mariadb` gets `db_password` and `db_root_password`, and `wordpress` gets `db_password` and `credentials`.

## 2. Build and launch

```sh
make
```

The Makefile reads `srcs/.env`, checks that the three secret files exist and are not empty, restricts their permissions (`700` on `secrets/`, `600` on the files), creates `/home/$LOGIN/data/mariadb` and `/home/$LOGIN/data/wordpress`, and then runs:

```sh
docker compose -f srcs/docker-compose.yml --env-file srcs/.env up -d --build
```

Compose creates the `inception` network and the two volumes, builds the three images (`mariadb:inception`, `wordpress:inception`, `nginx:inception`) and starts the containers in dependency order: mariadb → wordpress → nginx.

What each entrypoint does on first start:

| Container | `tools/init.sh` |
|---|---|
| mariadb | Initialises the data directory, creates the database and `MYSQL_USER@'%'`, sets the root password, then `exec mysqld` |
| wordpress | Waits for MariaDB (max 30 tries), downloads WordPress, creates `wp-config.php`, installs the site, creates both users, then `exec php-fpm8.2 -F` |
| nginx | Generates a self-signed certificate, sets `server_name`, runs `nginx -t`, then `exec nginx -g 'daemon off;'` |

On later starts every one-time step is skipped, and only the daemon is launched.

## 3. Managing containers and volumes

### Makefile targets

| Target | Effect |
|---|---|
| `make` / `make all` | Check secrets, create the data folders, build images if needed and start the stack (`up -d --build`) |
| `make stop` | Stop the containers without removing them |
| `make start` | Start containers previously stopped with `make stop` |
| `make ps` | Show the state of the project's containers |
| `make logs` | Follow the logs of all services (Ctrl+C to exit) |
| `make down` | Stop and remove the containers and the `inception` network. Volumes and data are kept |
| `make clean` | `down`, then `down -v --rmi all`: also removes the two Docker volume objects and the three project images. The files in `/home/$LOGIN/data` are **kept** |
| `make fclean` | `clean`, then `sudo rm -rf /home/$LOGIN/data` (**all site data lost**; asks for your sudo password) and `docker system prune -af`, which removes **every** unused image, container, network and build cache on the machine, including `debian:bookworm` |
| `make re` | `fclean` then `all`: rebuild and reinstall everything from scratch |

### Useful Docker commands

```sh
# State
docker ps                              # running containers
docker compose -f srcs/docker-compose.yml ps
docker images                          # mariadb/wordpress/nginx with tag "inception"
docker volume ls                       # mariadb_data, wordpress_data
docker network ls                      # inception

# Logs
docker logs -f wordpress
docker compose -f srcs/docker-compose.yml logs -f

# Shell inside a container
docker exec -it mariadb bash
docker exec -it wordpress bash
docker exec -it nginx bash

# Database
docker exec -it mariadb mariadb -u root -p
#   SHOW DATABASES;  USE wordpress;  SELECT user_login FROM wp_users;

# WordPress from the command line
docker exec -it wordpress wp user list --allow-root

# Rebuild one service after changing its files
docker compose -f srcs/docker-compose.yml up -d --build wordpress

# Inspect a volume
docker volume inspect wordpress_data
```

## 4. Where the data lives and how it persists

| Volume | Mounted at (container) | Stored at (host) | Contents |
|---|---|---|---|
| `mariadb_data` | `/var/lib/mysql` in `mariadb` | `/home/crmorale/data/mariadb` | Database files |
| `wordpress_data` | `/var/www/html` in `wordpress` and `nginx` | `/home/crmorale/data/wordpress` | WordPress core, themes, plugins, uploads, `wp-config.php` |

Both are **named volumes** using the `local` driver, with `driver_opts` that place their data in the host folders above.

Persistence:

- `make down`, a crash or a VM reboot **does not** lose data:
  - After `make down`, the next `make` creates new containers.
  - After a crash or a reboot, Docker restarts the same containers (`restart: always`).
  - In both cases the entrypoints see that setup is already done and only start the daemons.
- Passwords are applied only at creation time. MariaDB stores the users and their passwords in `/home/$LOGIN/data/mariadb`, and WordPress writes the database password into `wp-config.php`. Editing `secrets/db_password.txt` afterwards breaks the connection between WordPress and MariaDB. To change it, run `make fclean`, edit the secrets, then run `make`.
- Only `make fclean`, or deleting `/home/crmorale/data` by hand, erases the data. The next `make` installs everything from scratch.
- The TLS certificate is not on a volume. It is regenerated whenever the nginx container is recreated.
