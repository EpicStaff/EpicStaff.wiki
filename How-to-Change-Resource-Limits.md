<!-- page-type: setup -->
<!-- covers: src/env.yaml, src/docker-compose.yaml, scripts/envtool.py -->
This page shows how to change the memory and CPU limits of the containers of EpicStaff.

Each container of EpicStaff has a memory limit and a limit for the number of processes. These limits stop one service from using all the memory of the server. If a process uses more memory than the limit of its container, the operating system stops the process.

## The settings of the limits

Some services use more memory when they have more work. For each of these services, `src/.env` has a memory setting and a CPU setting. A CPU setting of `0` means no limit.

The names of the settings do not always match the names of the services. Use this table:

| Service | Memory setting | Default | CPU setting | Default |
|---|---|---|---|---|
| `django_app` | `DJANGO_MEMORY` | `4g` on a server, `1536m` on your own computer | `DJANGO_CPUS` | `0` |
| `crewdb` | `CREWDB_MEMORY` | `2g` | `CREWDB_CPUS` | `0` |
| `redis` | `REDIS_MEMORY` | `512m` | `REDIS_CPUS` | `0` |
| `crew` | `CREW_MEMORY` | `2g` | `CREW_CPUS` | `0` |
| `agent` | `AGENT_MEMORY` | `1g` | `AGENT_CPUS` | `0` |
| `opensearch` | `OPENSEARCH_MEMORY` | `2g` | `OPENSEARCH_CPUS` | `0` |
| `knowledge_new` | `KNOWLEDGE_MEMORY` | `2g` | `KNOWLEDGE_CPUS` | `0` |
| `chat` | `CHAT_MEMORY` | `1g` | `CHAT_CPUS` | `0` |
| `plugins_db` | `PLUGINS_DB_MEMORY` | `2g` | `PLUGINS_DB_CPUS` | `0` |
| `sandbox_new` | `SANDBOX_MEMORY` | `1g` | `SANDBOX_CPUS` | `0` |
| `sandbox_worker` | `SANDBOX_WORKER_MEMORY` | `2g` | `SANDBOX_WORKER_CPUS` | `0` |
| `es_plugins` | `ES_PLUGINS_MEMORY` | `4g` | `ES_PLUGINS_CPUS` | `2` |

Some settings need more information:

- `opensearch` runs only when the session audit or the user audit is on. `OPENSEARCH_JAVA_OPTS` sets the Java memory of OpenSearch. This memory is a part of `OPENSEARCH_MEMORY`.
- Redis uses at most 75% of `REDIS_MEMORY` for its data. Above that, Redis refuses to write.
- `chat` runs only when Conversations is on. `plugins_db` and `es_plugins` run only when plugins are on.
- `SANDBOX_WORKER_PIDS` sets the number of processes of `sandbox_worker`. The default is `4096`.

The file `src/env.yaml` lists all these settings. The other services have fixed limits in `src/docker-compose.yaml`, for example `epicstaff-nginx`, `webhook` and `realtime`.

## Change the memory limits with the setup tool

On a server, the setup tool sets the memory limits from the memory of the server. It keeps some memory free for the operating system: 1 GB, or 10% of the memory if that is more. It does not change the fixed limits or the CPU settings.

1. Open a terminal in the folder of your installation: `EpicStaff`, or `epicstaff-vX.Y.Z` for a release bundle.
2. Run the setup tool with production settings. On Linux and macOS:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

   On Windows, in PowerShell:

   ```powershell
   docker run --rm -it -v "${PWD}:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --root-user-action=ignore --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

3. In the setup tool, choose `Tune performance and limits`.
4. Answer the questions about the server size, the code time limit and the logging. To keep a value, choose `Keep current`.
5. At `Memory limits of the containers?`, choose `Fit to this machine`.
6. Start EpicStaff again with the new limits:

   ```bash
   cd src
   docker compose up -d
   ```

Result: the containers start again with the new limits. The setup tool shows how much memory the containers get and how much stays free.

The setup tool does not set a limit below a minimum for each service. The limits of `django_app` and `chat` always follow the number of their workers. The setup tool does not make them smaller.

> Note: The setup tool asks about the memory only with production settings, and only when it can read the memory of the server. If it cannot, it shows `Could not detect the memory: keeping the default limits; check they fit this machine.`

> Note: When you change the features with `Change features`, the setup tool also fits the memory limits again.

> Note: `docker compose restart` does not apply new limits. It keeps the old limits.

> Note: Always run `scripts/envtool.py` with `--setup` or `--update`. Without one of them, it writes a new `src/.env`, and you lose the passwords. `--update` only adds the settings that are missing.

## Change a limit by hand

1. Open `src/.env` in a text editor.
2. Change the setting of the service, for example `CREW_CPUS=2` or `CREW_MEMORY=3g`.
3. Save the file.
4. Start EpicStaff again with the new limits:

   ```bash
   cd src
   docker compose up -d
   ```

Result: the containers start again with the new limit.

## Logs of the containers

Each container keeps at most 50 MB of logs, in five files of 10 MB. When the files are full, Docker deletes the oldest lines. To keep more, change `max-size` and `max-file` in `x-bounded-logs` in `src/docker-compose.yaml`. You can also send the logs to your own system that collects them.

> Note: A limit for all of EpicStaff together is part of the setup of the server. EpicStaff does not set it.
