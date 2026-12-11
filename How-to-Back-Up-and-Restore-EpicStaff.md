<!-- page-type: setup -->
<!-- covers: src/docker-compose.yaml, src/env.yaml, .github/release-bundle/INSTALL.md, docs/plugins/operator/enable-plugins.md -->
This page shows how to make a backup of the data of EpicStaff and how to restore it.

EpicStaff keeps its data in Docker volumes and its passwords in the file `src/.env`. A full backup has both. Make a backup before each upgrade.

The commands on this page are for a terminal on Linux or macOS. On Windows, run them in Git Bash. Before the commands, run `export MSYS_NO_PATHCONV=1` in the same Git Bash window. Without it, Git Bash changes the paths in the commands, and the backup fails.

## What to back up

- `src/.env`. It holds the passwords of the databases. Without this file, EpicStaff cannot open a restored database. Keep the copy private.
- The folder `src/nginx/certs`, if nginx gives HTTPS. It holds the certificates. Without them, nginx does not start.
- The volumes in the table below.

| Volume | What it holds |
|---|---|
| `crew_pgdata` | The main database of EpicStaff. |
| `rustfs_data` | The object storage: the files of Storage, the avatars and the content of the documents of knowledge collections. |
| `sandbox_venvs` | The virtual environments and the custom libraries. |
| `media_data` | The files that EpicStaff gives out under the address `/media`. |
| `opensearch_data` | The audit events, when the session audit or the user audit is on. |
| `auditor_data` | The audit exports, when the session audit or the user audit is on. |
| `redis_data` | The data of the Redis service. |
| `chat_pgdata` | The database of Conversations, when Conversations is on. |
| `plugins_pgdata` | The databases of the plugins, when plugins are on. |
| `es_plugins_data` | The files of the plugins and the backups that plugins make of their databases, when plugins are on. |
| `plugin_spa` | The pages of the approved plugins, when plugins are on. |

Back up all volumes at the same moment. This is very important for these volumes:

- `crew_pgdata` and `rustfs_data`. The main database holds the list of the documents, and `rustfs_data` holds their content. A backup of the database alone does not hold the documents.
- `plugins_pgdata` and `crew_pgdata`.

The volumes `plugin_egress_policy`, `django_app_tmp`, `knowledge_new_tmp` and `code_instances` need no backup.

## Find the names of the volumes

The names of the volumes on your server can have a prefix:

- The volumes `crew_pgdata`, `sandbox_venvs`, `media_data` and `opensearch_data` get the value of `INSTANCE_PREFIX` in `src/.env` as a prefix. Usually, this value is empty.
- The other volumes get a prefix from Docker Compose, for example `src_rustfs_data`. This prefix is the name of the folder, `src`, unless `COMPOSE_PROJECT_NAME` in `src/.env` sets a different value.

To see the names, run this command:

```bash
docker volume ls
```

A volume of a feature that you never turned on can be missing. Use only the names that `docker volume ls` shows.

## Make a backup

### Before you start

- Make sure that the backup folder has enough free disk space for all volumes.
- EpicStaff stops during the backup. Plan a time when nobody uses it.

### Steps

1. Open a terminal in the `src` folder of your installation.
2. Stop EpicStaff. The containers and the volumes stay:

   ```bash
   docker compose stop
   ```

3. Make a backup folder. Replace the path with your own folder:

   ```bash
   BACKUP_DIR="$HOME/epicstaff-backup"
   mkdir -p "$BACKUP_DIR"
   ```

4. Copy each volume to a file in the backup folder. Change the list of volumes to the names that `docker volume ls` shows:

   ```bash
   for volume in crew_pgdata src_rustfs_data sandbox_venvs media_data opensearch_data src_auditor_data src_redis_data src_chat_pgdata src_plugins_pgdata src_es_plugins_data src_plugin_spa; do
     docker run --rm -v "$volume":/data:ro -v "$BACKUP_DIR":/backup alpine tar -czf "/backup/$volume.tgz" -C /data .
   done
   ```

5. Copy `src/.env` and the certificates to the backup folder:

   ```bash
   cp .env "$BACKUP_DIR/src.env"
   mkdir -p "$BACKUP_DIR/certs"
   cp -r nginx/certs/. "$BACKUP_DIR/certs/"
   ```

6. Start EpicStaff again:

   ```bash
   docker compose up -d
   ```

Result: the backup folder has one `.tgz` file for each volume, the file `src.env` and the folder `certs`.

> Note: The backup holds all data and all passwords of EpicStaff. Keep it in a safe place.

## Restore a backup

### Before you start

- Have the backup folder with the `.tgz` files, `src.env` and `certs`.
- To go back to an earlier release after an upgrade, use the folder of that release. For an installation from the source, go to the tag of that release with `git checkout`.

> [!WARNING]
> The restore replaces all data in the volumes with the data of the backup. You lose the changes that people made after the backup.

### Steps

1. Open a terminal in the `src` folder of your installation.
2. Stop EpicStaff and remove its containers. Do not add `-v`:

   ```bash
   docker compose down
   ```

3. Put back the copy of `src/.env` and the certificates:

   ```bash
   BACKUP_DIR="$HOME/epicstaff-backup"
   cp "$BACKUP_DIR/src.env" .env
   cp -r "$BACKUP_DIR/certs/." nginx/certs/
   ```

4. If the volumes `crew_pgdata`, `sandbox_venvs`, `media_data` and `opensearch_data` do not exist, create them:

   ```bash
   for volume in crew_pgdata sandbox_venvs media_data opensearch_data; do
     docker volume create "$volume"
   done
   ```

5. Let Docker Compose create the other volumes and the containers, but do not start them:

   ```bash
   docker compose up --no-start
   ```

6. Put the data of each volume back. Use the same list of volumes as in the backup:

   ```bash
   for volume in crew_pgdata src_rustfs_data sandbox_venvs media_data opensearch_data src_auditor_data src_redis_data src_chat_pgdata src_plugins_pgdata src_es_plugins_data src_plugin_spa; do
     docker run --rm -v "$volume":/data -v "$BACKUP_DIR":/backup alpine sh -c "find /data -mindepth 1 -delete && tar -xzf /backup/$volume.tgz -C /data"
   done
   ```

7. Start EpicStaff:

   ```bash
   docker compose up -d
   ```

Result: EpicStaff starts with the data of the backup. Next, [check the restore](#check-the-restore).

> Note: Restore the databases of the plugins only as a copy of the `plugins_pgdata` volume. Do not restore them with `psql` or `pg_restore`.

## Check the restore

1. Run this command and make sure that all services run:

   ```bash
   docker compose ps
   ```

2. Log in to EpicStaff.
3. Open **Flows** and make sure that your flows are there.
4. In **Storage**, open the **Files** tab and download a file.
5. In **Storage**, open the **Knowledge** tab and open a document of a knowledge collection.
6. If the session audit or the user audit is on, open **Audit** and make sure that the events are there.

Result: EpicStaff shows the data of the moment of the backup.
