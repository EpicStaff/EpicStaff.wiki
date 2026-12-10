<!-- page-type: setup -->
<!-- covers: .github/release-bundle/INSTALL.md, src/docker-compose.yaml, src/.env.example, src/env.yaml, scripts/envtool.py, src/django_app/django_app/settings/webhook.py, src/django_app/tables/migrations/0299_delete_unstored_document_content.py, src/django_app/tables/migrations/0300_clamp_chunk_overlap_to_half_size.py, src/django_app/tables/migrations/0301_deactivate_unschedulable_schedule_triggers.py, src/django_app/tables/migrations/0310_twilio_channels_leave_webhook_triggers.py, frontend/src/app/shared/components/webhook-legacy-url/ -->
This page shows how to move EpicStaff to a newer release, and what else to do for the upgrade to this release.

After the upgrade, EpicStaff runs the published images of the new release. The steps are different for an installation on your own computer, on a server from the source, and on a server from the release bundle. For the installations, see [How to install EpicStaff](How-to-Install-EpicStaff).

## Before you start

- Find the new release on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`. Read its release notes.
- [Make a backup](How-to-Back-Up-and-Restore-EpicStaff) of `src/.env` and of the Docker volumes. When EpicStaff starts, it changes the database for the new release.

> [!WARNING]
> You cannot go back to an earlier release without the backup. For example, after the upgrade to this release, the old webhook settings are gone, and an earlier release cannot import export files from this release.

## Manual steps for this release

The upgrade to this release needs more work than other upgrades. Do the work in this section together with the procedure for your installation.

### Before the upgrade

1. Make a backup of the main database, `src/.env` and the `rustfs_data` volume, at the same moment. See [How to back up and restore EpicStaff](How-to-Back-Up-and-Restore-EpicStaff).
2. If the audit trail is on, save the changes that you made to the security settings of OpenSearch as `admin`.

From this release, the content of the documents of knowledge collections is in the `rustfs_data` volume, not in the database. A backup of the database alone does not hold the documents.

### What changes when EpicStaff starts

- The first start takes longer. `django_app` copies each document of the knowledge collections to the object storage. Until the copy is complete, `django_app` is not healthy. `docker compose logs django_app` shows `Moved … of … document contents to object storage`. If the copy stops, it continues at the next start.
- If the audit trail is on, OpenSearch resets its security settings on the first start. This can take some minutes. OpenSearch undoes the changes that you made as `admin`.
- Webhook triggers no longer use ngrok. Each webhook trigger gets a new address on your public address. The release removes the settings `WEBHOOK_NGROK_AUTHTOKEN`, `WEBHOOK_NGROK_DOMAIN`, `WEBHOOK_TUNNEL` and `WEBHOOK_USE_TUNNEL`. Port 8009 is no longer open on the server.
- EpicStaff makes a [voice channel](Voice-Channels) offline if its webhook trigger was offline or in the Recycle Bin.
- The chunk overlap of a knowledge collection cannot be more than half of the chunk size. A larger overlap becomes half of the chunk size. An indexed RAG with a changed overlap becomes **Outdated**.
- EpicStaff turns off each **Schedule Trigger** that repeats with an interval longer than one year.
- The containers get memory and CPU limits from `src/.env`. See [How to change resource limits](How-to-Change-Resource-Limits).

> [!WARNING]
> The upgrade deletes the documents that belong to no knowledge collection. No member can open these documents in EpicStaff. After the upgrade, only your backup has them.

### Set the public address

On a server, the setup tool cannot make a value for `WEBHOOK_PUBLIC_BASE_URL`. `Add missing settings` only adds the line `# WEBHOOK_PUBLIC_BASE_URL=<enter your value>` to `src/.env`. Until you set the value, no service of EpicStaff starts.

1. Open `src/.env` in a text editor.
2. Find the line `# WEBHOOK_PUBLIC_BASE_URL=<enter your value>`.
3. Remove `# ` at the start of the line.
4. Replace `<enter your value>` with the public address of the server, for example `https://epicstaff.example.com`.
5. Save the file.

The public address has the scheme, the host and, only if necessary, the port. It has no path. Usually, it is the same address as `DJANGO_FRONTEND_BASE_URL` in the same file. The setup tool gives both settings the same value on a new server.

Telegram and Twilio need a public address with `https`. If you use your own tunnel, it must send only the paths `/webhooks/` and `/voice/` to EpicStaff. Set `WEBHOOK_PUBLIC_BASE_URL` to the address of the tunnel.

### After the upgrade

1. Open the **Webhook Triggers** tab of **Settings**.
2. Give the new address of each webhook trigger to the systems that send requests to it.
3. When all systems use the new address, click **Stop old URL** on the card of the webhook trigger.
4. Open the **Voice / Twilio** tab of **Settings**.
5. For each voice channel, click the edit icon (pencil).
6. Click **Save**.
7. If a voice channel is offline, turn on **Online** on its card.
8. In **Storage**, open the **Knowledge** tab.
9. Index again each RAG with the status **Outdated**. See [Knowledge collections](Knowledge-Collections#status).
10. If a **Schedule Trigger** repeated less often than once a year, open the node in the flow editor.
11. In **Repeat every**, set an interval of one year or less.
12. Turn on **Is active**.
13. Click **Save**.
14. If you run more workers than the default, [check the memory limits](How-to-Change-Resource-Limits).

Until you click **Stop old URL**, a webhook trigger that existed before the upgrade also accepts requests on its old address.

> Note: Upgrade all services at the same time. The new voice service refuses Twilio calls from a `django_app` of an older release.

> Note: If a load balancer or a tunnel is in front of nginx, add it to `NGINX_TRUSTED_PROXIES`. If you do not, a webhook trigger with a list of allowed senders refuses all requests. See [Behind a load balancer](How-to-Install-EpicStaff#behind-a-load-balancer).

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
2. Get the new release, as in step 2 above.
3. In `src/.env`, change `IMAGE_TAG` to the tag of the new release, for example `IMAGE_TAG=vX.Y.Z`.
4. Run the setup tool with production settings:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

5. In the setup tool, choose `Add missing settings`. The tool makes the passwords and keys that the new settings need.
6. If the tool shows `needs a value` for a setting, set it in `src/.env`. For `WEBHOOK_PUBLIC_BASE_URL`, see [Set the public address](#set-the-public-address).
7. If you use the signed images of a release, [verify](How-to-Verify-a-Release) the `docker-compose.yaml` of the new release. Then copy it to `src/docker-compose.yaml`.
8. Download the images of the release and start EpicStaff again:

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

## If something goes wrong

| Message or problem | What to do |
|---|---|
| `required variable … is missing a value` | A setting is missing or empty in `src/.env`, and no service starts. Run the setup tool, choose `Add missing settings`, and set the settings that it shows after `needs a value`. |
| `required variable WEBHOOK_PUBLIC_BASE_URL is missing a value` | [Set the public address](#set-the-public-address). |
| `WEBHOOK_PUBLIC_BASE_URL='…' must be this server's public address …` | Change the value to the scheme, the host and, only if necessary, the port. Remove the path, for example `https://epicstaff.example.com`. |
| `django_app` is not healthy for a long time on the first start | Wait. It copies the documents of the knowledge collections. `docker compose logs django_app` shows the progress. |
| `opensearch` stays unhealthy on the first start | Wait. On the first start after the upgrade, OpenSearch can need more than five minutes. |
| A webhook trigger with a list of allowed senders refuses all requests | Add the load balancer or the tunnel to `NGINX_TRUSTED_PROXIES`. See [Behind a load balancer](How-to-Install-EpicStaff#behind-a-load-balancer). |
| The databases do not accept the passwords | The setup tool did not find your old `src/.env`. Copy the old `src/.env` to the new folder. |
