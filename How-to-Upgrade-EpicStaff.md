<!-- page-type: setup -->
<!-- covers: .github/release-bundle/INSTALL.md, src/docker-compose.yaml, src/.env.example, src/env.yaml, scripts/envtool.py, src/django_app/django_app/settings/webhook.py -->
This page shows how to move EpicStaff to a newer release.

After the upgrade, EpicStaff runs the published images of the new release. The steps are different for an installation on your own computer, on a server from the source, and on a server from the release bundle. For the installations, see [How to install EpicStaff](How-to-Install-EpicStaff).

## Before you start

- Find the new release on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`.
- Read the release notes of the new release and of each release that you skip. The release notes tell you which manual steps a release needs, for example a new setting, and when to do them.
- [Make a backup](How-to-Back-Up-and-Restore-EpicStaff) of `src/.env`, the certificates and the Docker volumes.

> [!WARNING]
> You cannot go back to an earlier release without the backup. When the new release starts, EpicStaff changes the database, and an earlier release cannot use it.

## Upgrade EpicStaff on your own computer

On your own computer, EpicStaff runs images that it built from the source. The upgrade changes it to the published images of the new release.

1. Open a terminal in the `EpicStaff` folder.
2. Get the new release. Replace `vX.Y.Z` with its tag:

   ```bash
   git fetch --tags
   git checkout vX.Y.Z
   ```

3. In `src/.env`, change `IMAGE_TAG=latest` to the tag of the release, for example `IMAGE_TAG=vX.Y.Z`.
4. Run the setup tool with development settings. On macOS and Linux, run this command:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup --dev"
   ```

   On Windows, run this command in PowerShell:

   ```powershell
   docker run --rm -it -v "${PWD}:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --root-user-action=ignore --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup --dev"
   ```

5. In the setup tool, choose `Add missing settings`.
6. Download the images of the release and start EpicStaff again:

   ```bash
   cd src
   docker compose pull
   docker compose up -d
   ```

Result: EpicStaff starts with the new release. It updates the database when it starts.

> Note: After this upgrade, do not use `docker compose up --build`. This command builds the images from the source again and replaces the images of the release.

> Note: If you keep `IMAGE_TAG=latest`, `docker compose pull` replaces your own images with the newest published images. These can be from a different release.

## Upgrade EpicStaff on a server from the source

On a server, EpicStaff already runs the published images of a release. `IMAGE_TAG` in `src/.env` names that release.

1. Open a terminal in the `EpicStaff` folder on the server.
2. If you copied the `docker-compose.yaml` of a release to `src/docker-compose.yaml`, put back the file of the repository. Otherwise, `git checkout` stops with an error:

   ```bash
   git checkout -- src/docker-compose.yaml
   ```

3. Get the new release, as in step 2 above.
4. In `src/.env`, change `IMAGE_TAG` to the tag of the new release, for example `IMAGE_TAG=vX.Y.Z`.
5. Run the setup tool with production settings:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

6. In the setup tool, choose `Add missing settings`. The tool makes the passwords and keys that the new settings need.
7. If the tool shows `needs a value` for a setting, set it in `src/.env`. For `WEBHOOK_PUBLIC_BASE_URL`, see [Set the public address](#set-the-public-address).
8. If you use the digests of the release, [verify](How-to-Verify-a-Release#verify-the-files-of-the-release) the `docker-compose.yaml` of the new release. Then copy it to `src/docker-compose.yaml`. See [Use the signed images of a release](How-to-Install-EpicStaff#use-the-signed-images-of-a-release).
9. Download the images of the release and start EpicStaff again:

   ```bash
   cd src
   docker compose pull
   docker compose up -d
   ```

Result: EpicStaff starts with the new release. It updates the database when it starts.

> Note: Always set `IMAGE_TAG` to a release tag on a server. Do not use `latest`.

## Upgrade EpicStaff on a server from the release bundle

Each release bundle unpacks into its own folder, `epicstaff-vX.Y.Z`. Copy your settings and certificates from the old folder to the new folder. If the setup tool does not find your `src/.env`, it makes new passwords, and the databases do not accept them.

1. Make a backup of `src/.env` in the folder of the old release.
2. Download the new release bundle and [verify it](How-to-Verify-a-Release).
3. Unpack the new bundle next to the folder of the old release.
4. Copy the settings file and the certificates to the new folder. Replace the tags with the old and the new release:

   ```bash
   cp epicstaff-<old-tag>/src/.env epicstaff-<new-tag>/src/.env
   cp -r epicstaff-<old-tag>/src/nginx/certs/. epicstaff-<new-tag>/src/nginx/certs/
   ```

5. Go to the new folder:

   ```bash
   cd epicstaff-<new-tag>
   ```

6. Run the setup tool with production settings, as in step 4 above.
7. In the setup tool, choose `Add missing settings`.
8. If the tool shows `needs a value` for a setting, set it in `src/.env`. For `WEBHOOK_PUBLIC_BASE_URL`, see [Set the public address](#set-the-public-address).
9. Start EpicStaff from the new folder:

   ```bash
   cd src
   docker compose up -d
   ```

Result: EpicStaff starts with the new release. It updates the database when it starts.

> Note: Always start EpicStaff from a folder with the name `src`. Docker Compose uses the name of the folder to find some volumes of EpicStaff. With a different name, EpicStaff does not find their data.

> Note: On Windows, the copy commands are in `INSTALL.md` in the release bundle.

## Set the public address

On a server, the setup tool cannot make a value for `WEBHOOK_PUBLIC_BASE_URL`. If the setting is missing, `Add missing settings` only adds the line `# WEBHOOK_PUBLIC_BASE_URL=<enter your value>` to `src/.env`. Until you set the value, no service of EpicStaff starts.

1. Open `src/.env` in a text editor.
2. Find the line `# WEBHOOK_PUBLIC_BASE_URL=<enter your value>`.
3. Remove `# ` at the start of the line.
4. Replace `<enter your value>` with the public address of the server, for example `https://epicstaff.example.com`.
5. Save the file.

The public address has the scheme, the host and, only if necessary, the port. It has no path. Usually, it is the same address as `DJANGO_FRONTEND_BASE_URL` in the same file. The setup tool gives both settings the same value on a new server.

Telegram and Twilio need a public address with `https`. If you use your own tunnel, it must send only the paths `/webhooks/` and `/voice/` to EpicStaff. Set `WEBHOOK_PUBLIC_BASE_URL` to the address of the tunnel.

## If something goes wrong

| Message or problem | What to do |
|---|---|
| `required variable … is missing a value` | A setting is missing or empty in `src/.env`, and no service starts. Run the setup tool, choose `Add missing settings`, and set the settings that it shows after `needs a value`. |
| `required variable WEBHOOK_PUBLIC_BASE_URL is missing a value` | [Set the public address](#set-the-public-address). |
| `WEBHOOK_PUBLIC_BASE_URL='…' must be this server's public address …` | Change the value to the scheme, the host and, only if necessary, the port. Remove the path, for example `https://epicstaff.example.com`. |
| `opensearch` stays unhealthy on the first start | Wait. On the first start, OpenSearch can need more than five minutes. |
| A webhook trigger with a list of allowed senders refuses all requests | Add the load balancer or the tunnel to `NGINX_TRUSTED_PROXIES`. See [Behind a load balancer](How-to-Install-EpicStaff#behind-a-load-balancer). |
| The databases do not accept the passwords | The setup tool did not find your old `src/.env`. Copy the old `src/.env` to the new folder. |
