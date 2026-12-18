<!-- page-type: setup -->
<!-- covers: scripts/install.sh, scripts/install.ps1, .github/release-bundle/INSTALL.md, src/docker-compose.yaml, src/.env.example, src/env.yaml, scripts/envtool.py, src/django_app/rbac/management/commands/create_superadmin.py, src/django_app/rbac/identity/first_setup_mode.py, src/django_app/django_app/settings/webhook.py -->
This page shows how to install EpicStaff with Docker, how to stop and remove it, and what to do when the installation fails.

EpicStaff runs in Docker on a computer or a server that you control. There are three ways to install it:

- On your own computer, to try EpicStaff. This uses development settings.
- On a server, from the release bundle. This uses production settings and needs no Git.
- On a server, from the source. This uses production settings.

## What the computer needs

- Docker with the `docker compose` command. On your own computer, Docker Desktop is enough.
- Git, for the installation on your own computer and for the installation from the source.
- Ports 80 and 443 must be free. EpicStaff opens these two ports on the computer. With development settings, it also opens ports 1025 and 8025 for a test mail service.
- Python is not necessary. The commands on this page run the setup tool in a Python container.

A CPU without AVX2 is not a problem. On x86_64 computers, the knowledge collections work without AVX2.

The repository gives no minimum for memory, disk space or the version of Docker. On a server, the setup tool reads the memory of the server and fits the memory limits of the containers to it. If the limits do not fit, it tells you. See [How to change resource limits](How-to-Change-Resource-Limits).

A server also needs these:

- A public address, for example `https://epicstaff.example.com`. Webhook triggers and voice channels use it.
- If nginx gives HTTPS, a certificate for this address.
- If you turn on plugins, a DNS record and a certificate for all names under the domain of the plugins.

## Install EpicStaff on your own computer

The development settings are only for a test on your own computer. Do not use them on a server.

1. Open a terminal. On Windows, open PowerShell.
2. Go to the folder where you want the `EpicStaff` folder.
3. On macOS and Linux, run this command:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/EpicStaff/EpicStaff/main/scripts/install.sh | sh
   ```

   On Windows, run this command in PowerShell:

   ```powershell
   irm https://raw.githubusercontent.com/EpicStaff/EpicStaff/main/scripts/install.ps1 | iex
   ```

4. Answer the four questions of the setup tool: `Enable conversations?`, `Enable session audit trail?`, `Enable user audit trail?` and `Enable plugins?`.
5. Wait until EpicStaff builds and starts. The first build can take some minutes.
6. If you turned on plugins, open `http://epicstaff.localhost` in your browser.
7. If you did not turn on plugins, open `http://localhost` in your browser.
8. Create your account on the sign-up page. This first account becomes the superadmin.
9. In **Organization Name**, enter a name for your organization.
10. Click **Continue**.
11. Click **Start working**.

Result: EpicStaff opens the **Agents** page. Next, [set up your first AI model](How-to-Set-Up-Your-First-AI-Model).

> Note: In step 11, **Set up organizations** opens the **Organizations** tab of [Administration](Administration) instead.

The command does these things:

1. It downloads the `main` branch of EpicStaff into the `EpicStaff` folder.
2. It runs the setup tool, which writes the settings file `src/.env`.
3. It creates the volumes and the network of EpicStaff.
4. It builds the images from the source and starts EpicStaff with `docker compose up --build`.

EpicStaff then runs in the terminal and shows the logs of its services. To see the details, read `scripts/install.sh` or `scripts/install.ps1` in the repository.

> Note: The first three questions have the answer yes by default. Plugins are off by default.

> Note: With development settings, the sign-up page creates the first account. With production settings, the sign-up page cannot do this.

## Install EpicStaff on a server from the release bundle

The release bundle is the file `epicstaff-vX.Y.Z.tar.gz` on the page of each release. It contains everything that a server needs to run the release. Docker downloads the images of the release and builds nothing.

### Before you start

- Find the release that you want on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`.

### Steps

1. From the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page, download `epicstaff-vX.Y.Z.tar.gz` and `epicstaff-vX.Y.Z.tar.gz.sigstore.json`.
2. [Verify the release bundle](How-to-Verify-a-Release).
3. Unpack the bundle and go to its folder:

   ```bash
   tar -xzf epicstaff-vX.Y.Z.tar.gz
   cd epicstaff-vX.Y.Z
   ```

4. Follow the steps in `INSTALL.md` in this folder. They create `src/.env`, the volumes and the network, and start EpicStaff.
5. In the `src` folder, create the first account, the superadmin:

   ```bash
   docker compose exec django_app python manage.py create_superadmin
   ```

6. Enter the email address and the password of the superadmin.
7. In your browser, open the public address of EpicStaff.
8. Log in with the email address and the password of the superadmin.

> Note: The command also creates your first organization, with the name `Organization`. To use another name, add `--org-name "<name>"` to the command. You can rename the organization later on the **Organizations** tab of **Administration**.

> Note: `INSTALL.md` uses the same setup tool as the steps below. It also tells you where to put the certificates when nginx gives HTTPS.

## Install EpicStaff on a server from the source

### Before you start

- Find the release that you want on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`.

### Steps

1. On the server, download the source of EpicStaff:

   ```bash
   git clone https://github.com/EpicStaff/EpicStaff.git
   cd EpicStaff
   ```

2. Go to the release that you want. Replace `vX.Y.Z` with its tag:

   ```bash
   git checkout vX.Y.Z
   ```

3. Create the settings file `src/.env` with production settings. On a Linux server, run this command:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

   On a Windows server, run this command in PowerShell:

   ```powershell
   docker run --rm -it -v "${PWD}:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --root-user-action=ignore --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

4. Answer the questions of the setup tool. The list below shows what it asks.
5. Do the work in the `Next steps` panel of the setup tool, for example put the certificate in `src/nginx/certs`.
6. Create the volumes and the network that EpicStaff uses:

   ```bash
   docker volume create sandbox_venvs
   docker volume create crew_pgdata
   docker volume create media_data
   docker volume create opensearch_data
   docker network create mcp-network
   ```

7. Download the images of the release and start EpicStaff:

   ```bash
   cd src
   docker compose pull
   docker compose up -d
   ```

8. Create the first account, the superadmin:

   ```bash
   docker compose exec django_app python manage.py create_superadmin
   ```

9. Enter the email address and the password of the superadmin.
10. In your browser, open the public address of EpicStaff.
11. Log in with the email address and the password of the superadmin.

Result: EpicStaff shows its main page. Next, [set up your first AI model](How-to-Set-Up-Your-First-AI-Model).

> Note: The command also creates your first organization, with the name `Organization`. To use another name, add `--org-name "<name>"` to the command. You can rename the organization later on the **Organizations** tab of **Administration**.

> Note: If `INSTANCE_PREFIX` in `src/.env` is not empty, put its value in front of each volume name, for example `branch-crew_pgdata`.

> Note: If a superadmin already exists, `create_superadmin` shows `Superadmin already exists - nothing to do.`

### What the setup tool asks

- `Public URL of this deployment`: the public address that people use to open EpicStaff, for example `https://epicstaff.example.com`. Webhook triggers and voice channels use the same address. The tool writes it to `DJANGO_FRONTEND_BASE_URL` and `WEBHOOK_PUBLIC_BASE_URL` in `src/.env`. The address has the scheme, the host and, only if necessary, the port. It has no path. Telegram and Twilio need an address with `https`.
- `How do users reach it?`: the choices are:
  - `HTTPS, nginx holds the certificate (in src/nginx/certs)`
  - `HTTPS, a load balancer or proxy in front holds the certificate`
  - `Plain HTTP (LAN or VPN, no domain)`
- The features: Conversations, the session audit trail, the user audit trail and plugins. If you turn on plugins, the tool also asks for the address of the plugins. Then it tells you which DNS record to make. If plugins cannot work with your public address, the tool tells you why.
- `Release tag to pull (IMAGE_TAG)`: the tag of the release, for example `vX.Y.Z`. The tool does not accept `latest`.
- `Retention`: how long EpicStaff keeps finished sessions, the chats of Conversations and audit events. The choices are `Keep forever`, `30 days`, `90 days`, `180 days` and `365 days`. A member with the **Org Admin** role can change it for their organization.
- `Adjust advanced settings (server size, code time limit, logging, memory limits)?`: the default answer is no. Then the tool selects the server size from the number of CPUs and the memory, and shows it.

The tool always fits the memory limits of the containers to the memory of the server. If they do not fit, it shows `Memory limits do not fit` and asks `Continue anyway?`. If you answer no, it asks for the features and the server size again.

The tool makes all passwords and keys and writes them to `src/.env`. Keep this file private and make a backup of it. The databases use the passwords in this file.

> Note: If you use your own tunnel, it must send only the paths `/webhooks/` and `/voice/` to EpicStaff. Set `WEBHOOK_PUBLIC_BASE_URL` to the address of the tunnel.

> Note: You can run the setup tool again later. It can change the features, change the limits, add the settings that a newer release needs, or start again. It keeps the passwords of the databases.

### Behind a load balancer

The setup tool does not ask for the load balancer. If a load balancer or a proxy is in front of nginx, set these two settings in `src/.env` by hand:

- `NGINX_TRUSTED_PROXIES`: the addresses of the load balancer, for example `192.0.2.10` or `192.0.2.0/28`.
- `NGINX_REAL_IP_ENABLED=true`.

The load balancer must set `X-Forwarded-Proto` and add the address of the client to `X-Forwarded-For` on each request. Without these settings, EpicStaff sees the address of the load balancer for each request. A webhook trigger with a list of allowed senders then refuses all requests.

## Use the signed images of a release

Each release has signed images and signed files. To check the signatures before you start EpicStaff, see [How to verify a release](How-to-Verify-a-Release).

The `docker-compose.yaml` of the release names each image of EpicStaff by its digest. So EpicStaff runs exactly the images that you verified. The release bundle contains this file.

An installation from the source names the images by the tag in `IMAGE_TAG`. To use the digests of the release in it, do these steps before step 7 of [Install EpicStaff on a server from the source](#install-epicstaff-on-a-server-from-the-source):

1. Download `docker-compose.yaml` of the release and [verify it](How-to-Verify-a-Release#verify-the-files-of-the-release).
2. Copy it to `src/docker-compose.yaml` in the `EpicStaff` folder. Use the file of the same release as the tag that you checked out.

Before the next upgrade, put back the file of the repository. See [Upgrade EpicStaff on a server from the source](How-to-Upgrade-EpicStaff#upgrade-epicstaff-on-a-server-from-the-source).

## Stop, start and remove EpicStaff

Run these commands in the `src` folder of your installation.

To stop EpicStaff, run this command. The containers and the data stay:

```bash
docker compose stop
```

To start EpicStaff again, or to apply a change in `src/.env`, run this command:

```bash
docker compose up -d
```

To remove the containers of EpicStaff, run this command. The data in the volumes stays:

```bash
docker compose down
```

To also delete the data, run these commands:

```bash
docker compose down -v
docker volume rm crew_pgdata sandbox_venvs media_data opensearch_data
```

Then delete the folder of the installation.

> [!WARNING]
> `docker compose down -v` deletes the volumes that Docker Compose created. These hold, for example, the files of Storage and the documents of the knowledge collections. `docker volume rm` deletes the main database. You cannot undo this. [Make a backup](How-to-Back-Up-and-Restore-EpicStaff) first.

> Note: `docker compose restart` does not read `src/.env` again. Use `docker compose up -d`.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| `EpicStaff needs git.` or `EpicStaff needs docker.` | Install the program, then run the install command again. |
| `./EpicStaff already exists.` | Run the install command from another folder, or remove the `EpicStaff` folder. |
| `The Docker volume crew_pgdata already exists` | Someone installed EpicStaff on this computer before. To keep the data, start the earlier installation with its own `src/.env`. To start from zero, delete the old volumes with `docker volume rm crew_pgdata sandbox_venvs media_data opensearch_data`. This deletes all data. |
| `required variable … is missing a value` | A setting is missing or empty in `src/.env`. Run the setup tool and choose `Add missing settings`, as in [How to upgrade EpicStaff](How-to-Upgrade-EpicStaff). Then set the settings that it shows after `needs a value`. Until then, no service starts. |
| `WEBHOOK_PUBLIC_BASE_URL='…' must be this server's public address …` | Change the value in `src/.env` to the scheme, the host and, only if necessary, the port. Remove the path, for example `https://epicstaff.example.com`. |
| `… does not exist: create it first by running without --update` | `src/.env` does not exist. Run the setup tool with `--setup`. |
| `--setup asks questions: run it in a terminal` | Run the setup tool in a terminal. In Docker, use `docker run -it`, as the commands on this page do. |
| nginx does not start, and HTTPS is on | Put the certificate files in `src/nginx/certs`. The output of `docker compose logs epicstaff-nginx` names the missing file. |
| The databases do not accept the passwords | The setup tool made new passwords, because it did not find your old `src/.env`. Put back your copy of the old `src/.env`. If you used `Start over`, the tool saved the old file as `src/.env.backup.env`. |
| `opensearch` stays unhealthy on the first start | Wait. On the first start, OpenSearch can need more than five minutes. |
| Behind a load balancer, the browser blocks some links, for example avatars | Set `NGINX_TRUSTED_PROXIES` and `NGINX_REAL_IP_ENABLED`, as in [Behind a load balancer](#behind-a-load-balancer). |
