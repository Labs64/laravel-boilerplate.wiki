Run these in the project folder. `make help` lists the shortcuts.

## Containers

| Task | Command |
| --- | --- |
| Build and start | `make up` |
| Stop (the database is kept) | `make down` |
| List containers | `docker compose ps` |
| Follow all logs | `make logs` |
| Follow one service | `docker compose logs -f nginx` |
| Shell in the PHP container | `make shell` |
| Run an Artisan command | `docker compose exec laravel-env php artisan route:list` |

The services are `laravel-env` (PHP and Node.js), `nginx`, `mysql` (MariaDB), `mailpit` and `phpmyadmin`.

## Database

Open a database prompt, using the password from your `.env`:

```bash
docker compose exec mysql sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"'
```

Back up:

```bash
docker compose exec -T mysql sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"' > backup.sql
```

Restore. This replaces the tables contained in the backup:

```bash
docker compose exec -T mysql sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"' < backup.sql
```

## Start over

Delete this project's containers **and its database**:

```bash
docker compose -f docker-compose.yml -f docker-compose.utils.yml down -v
```

Then run `make setup`.

To also remove installed dependencies and built files, run `./dockerfiles/bin/prj-clean.sh`.

## Free disk space

`docker system df` shows what Docker uses. `docker system prune` removes stopped containers, unused networks, dangling images and unused build cache. It affects **all projects** on your machine, so read its confirmation prompt first.
