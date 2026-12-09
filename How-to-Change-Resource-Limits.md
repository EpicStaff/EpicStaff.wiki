<!-- page-type: setup -->
<!-- covers: src/env.yaml, src/docker-compose.yaml, scripts/envtool.py -->
# How to change resource limits

Each container of EpicStaff has a memory limit and a limit for the number of processes. These limits stop one service from using all the memory of the server. If a process uses more memory than the limit of its container, the operating system stops the process.

Some services use more memory when they have more work, for example `django_app`, `crew` and `agent`. For each of these services, `src/.env` has two settings:

- `<SERVICE>_MEMORY`: the memory limit, for example `CREW_MEMORY=2g`.
- `<SERVICE>_CPUS`: the number of CPUs that the service can use. `0` means no limit.

The file `src/env.yaml` lists all these settings. The other services have fixed limits in `src/docker-compose.yaml`.

## Change the memory limits with the setup tool

On a server, the setup tool sets the memory limits from the memory of the server. It keeps some memory free for the operating system. It does not change the fixed limits or the CPU settings.

1. Open a terminal in the `EpicStaff` folder.
2. Run the setup tool with production settings:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

3. In the setup tool, choose `Tune performance and limits`.
4. Answer the questions of the setup tool.
5. Start EpicStaff again with the new limits:

   ```bash
   cd src
   docker compose up -d
   ```

Result: The containers start again with the new limits.

> Note: `docker compose restart` does not apply new limits. It keeps the old limits.

> Note: Always run `scripts/envtool.py` with `--setup`. Without `--setup`, it writes a new `src/.env` with new passwords, and the databases do not accept them.

## Change a CPU setting

1. Open `src/.env` in a text editor.
2. Change the `<SERVICE>_CPUS` setting of the service, for example `CREW_CPUS=2`.
3. Save the file.
4. Start EpicStaff again with the new limits:

   ```bash
   cd src
   docker compose up -d
   ```

## Logs of the containers

Each container keeps at most 50 MB of logs, in five files of 10 MB. When the files are full, Docker deletes the oldest lines. To keep more, change `max-size` and `max-file` in `x-bounded-logs` in `src/docker-compose.yaml`. You can also send the logs to your own system that collects them.

> Note: A limit for all of EpicStaff together is part of the setup of the server. EpicStaff does not set it.
