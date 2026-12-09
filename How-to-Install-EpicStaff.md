<!-- page-type: setup -->
<!-- covers: scripts/install.sh, scripts/install.ps1, .github/release-bundle/INSTALL.md, src/docker-compose.yaml, src/.env.example, src/env.yaml, scripts/envtool.py, src/django_app/rbac/management/commands/create_superadmin.py, src/django_app/rbac/identity/first_setup_mode.py -->
# How to install EpicStaff

EpicStaff runs in Docker on a computer or a server that you control. This page shows three ways to install it:

- On your own computer, to try EpicStaff. This uses development settings.
- On a server, from the release bundle. This uses production settings and needs no Git.
- On a server, from the source. This uses production settings.

## Before you start

- Install Git.
- Install Docker Desktop, or Docker with the `docker compose` command.
- Find the release that you want on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`.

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

4. Answer the questions of the setup tool. It asks which optional features to turn on: Conversations, the audit trail and plugins.
5. Wait until EpicStaff builds and starts. The first build can take some minutes.
6. In your browser, open `http://localhost`.
7. Create your account on the sign-up page. This first account becomes the superadmin.
8. Enter a name for your organization.

Result: EpicStaff shows its main page. Next, [set up your first AI model](How-to-Set-Up-Your-First-AI-Model).

> Note: The command downloads the latest release into the `EpicStaff` folder, creates the settings file `src/.env` and the volumes, and starts EpicStaff. To see what it does, read `scripts/install.sh` or `scripts/install.ps1` in the repository.
> Note: With development settings, the sign-up page creates the first account. With production settings, the sign-up page cannot do this.

## Install EpicStaff on a server from the release bundle

The release bundle is the file `epicstaff-vX.Y.Z.tar.gz` on the page of each release. It contains everything that a server needs to run the release. Docker downloads the images of the release and builds nothing.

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
7. In your browser, open the public URL of EpicStaff.
8. Log in with the email address and the password of the superadmin.

> Note: `INSTALL.md` uses the same setup tool as the steps below. It also tells you where to put the certificates when nginx gives HTTPS.

## Install EpicStaff on a server from the source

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

4. Answer the questions of the setup tool. The list below shows what it asks.
5. Create the volumes and the network that EpicStaff uses:

   ```bash
   docker volume create sandbox_venvs
   docker volume create crew_pgdata
   docker volume create media_data
   docker volume create opensearch_data
   docker network create mcp-network
   ```

6. Download the images of the release and start EpicStaff:

   ```bash
   cd src
   docker compose pull
   docker compose up -d
   ```

7. Create the first account, the superadmin:

   ```bash
   docker compose exec django_app python manage.py create_superadmin
   ```

8. Enter the email address and the password of the superadmin.
9. In your browser, open the public URL of EpicStaff.
10. Log in with the email address and the password of the superadmin.

The setup tool asks for these settings:

- Public URL: the address that people use to open EpicStaff, for example `https://epicstaff.example.com`.
- Served: how people reach EpicStaff. The choices are:
  - HTTPS, with the certificate in nginx, in `src/nginx/certs`
  - HTTPS, with the certificate in your own load balancer or proxy
  - Plain HTTP, in a LAN or VPN
- Features: Conversations, the session audit trail, the user audit trail and plugins. If plugins cannot work with your public URL, the tool tells you why.
- Release: the release tag to download, for example `vX.Y.Z`. EpicStaff writes it to `IMAGE_TAG`.
- Retention: how long EpicStaff keeps finished sessions, the chats of Conversations and audit events. The choices are 30, 90, 180 or 365 days, or forever. Organization administrators can change it for their organization.
- Advanced settings (optional): the server size, the longest time that code may run, and the logging level.

The tool makes all passwords and keys and writes them to `src/.env`. Keep this file private.

> Note: You can run the setup tool again later. It can change the features, change the limits, add the settings that a newer release needs, or start again. It keeps the passwords of the databases.

## Use the signed images of a release

Each release has signed images and signed files. To check the signatures before you start EpicStaff, see [How to verify a release](How-to-Verify-a-Release).
