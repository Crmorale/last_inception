# User documentation

This guide explains how to use the Inception stack day to day, without needing to know how it is built.

## 1. What the stack provides

| Service | What it does for you |
|---|---|
| **Website** (nginx) | Serves the WordPress site over HTTPS at `https://crmorale.42.fr`. It is the only door into the system: port 443 only. |
| **WordPress** | The website and its administration panel. |
| **Database** (MariaDB) | Stores posts, pages, users and settings. It is not reachable from outside. |

Data is kept on the VM in `/home/crmorale/data/`, so it survives restarts.

## 2. Start and stop

Run these from the root of the project:

| Action | Command |
|---|---|
| Build (if needed) and start everything | `make` |
| Pause the containers without removing them | `make stop` |
| Resume containers paused with `make stop` | `make start` |
| Stop and remove the containers (data is kept) | `make down` |
| Start again after `make down` | `make` |
| Show the state of the containers | `make ps` |
| Follow the logs of all services (Ctrl+C to exit) | `make logs` |

The first start takes a few minutes: images are built and WordPress is downloaded and installed. Later starts take a few seconds.

## 3. Access the website

1. Make sure the domain points to the VM. This line must be in `/etc/hosts`:
   ```
   127.0.0.1 crmorale.42.fr
   ```
2. Open **https://crmorale.42.fr** in a browser.
3. The certificate is self-signed, so the browser shows a security warning. Accept it to continue: *Advanced → Continue*.

**Administration panel:** https://crmorale.42.fr/wp-admin

Two WordPress accounts exist:

| Account | Role | User name set in |
|---|---|---|
| Administrator | Full control of the site | `WP_ADMIN_USER` in `srcs/.env` |
| Second user | Author: can write and publish posts | `WP_USER` in `srcs/.env` |

## 4. Credentials

Passwords are **never** stored in `.env` or in the git repository. They live in the `secrets/` folder at the root of the project:

| File | Contains |
|---|---|
| `secrets/credentials.txt` | WordPress passwords: `WP_ADMIN_PASSWORD=...` and `WP_USER_PASSWORD=...` |
| `secrets/db_password.txt` | Password of the database user used by WordPress |
| `secrets/db_root_password.txt` | Password of the MariaDB `root` account |

User names and emails are in `srcs/.env`.

These files are ignored by git. The repository only contains templates (`secrets/*.txt.example` and `srcs/.env.example`). Copy each template without the `.example` suffix and replace the placeholder values before the first `make`. [DEV_DOC.md](DEV_DOC.md) gives the exact commands.

**Changing a password.** The passwords are applied only once: when the database and the site are created on the first `make`. Editing the secret files afterwards does **not** change them.

- WordPress passwords: change them in the panel (*Users → Profile*).
- Database passwords (`db_password.txt`, `db_root_password.txt`): do **not** edit these files while the data exists. WordPress would try to connect with the new password and fail. To use new database passwords, run `make fclean` (this **deletes all site data**), edit the files, then run `make`.

## 5. Check that everything is running

```sh
docker ps
```
The three containers `nginx`, `wordpress` and `mariadb` must be listed with status `Up`.

Other checks:

| Check | Command | Expected result |
|---|---|---|
| Logs of a service | `docker logs nginx` (or `wordpress`, `mariadb`) | No errors; last line says the service started |
| HTTPS answers | `curl -k -I https://crmorale.42.fr` | `HTTP/1.1 200 OK` (or a redirect) |
| Plain HTTP is closed | `curl -I http://crmorale.42.fr` | Connection refused |
| TLS 1.2 and 1.3 accepted | `openssl s_client -connect crmorale.42.fr:443 -tls1_2 </dev/null 2>/dev/null \| grep Protocol` (same with `-tls1_3`) | `Protocol: TLSv1.2` (or `TLSv1.3`) |
| Old TLS refused | `openssl s_client -connect crmorale.42.fr:443 -tls1_1 -cipher 'DEFAULT@SECLEVEL=0' </dev/null` | `alert protocol version`, sent by the server |
| Database is alive | `docker exec -it mariadb mariadb-admin ping -u root -p` (enter the root password) | `mysqld is alive` |

Modern OpenSSL clients disable TLS 1.1 themselves. Without `-cipher 'DEFAULT@SECLEVEL=0'`, the client refuses before contacting the server ("no protocols available"), so that test would prove nothing.

If a container crashes it restarts automatically. `docker ps` shows it back as `Up` after a few seconds.
