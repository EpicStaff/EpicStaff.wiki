<!-- page-type: setup -->
<!-- covers: README.md, src/docker-compose.yaml, src/.env.example, src/env.yaml, scripts/envtool.py -->
# How to upgrade EpicStaff

This page shows how to move EpicStaff to a newer release. After the upgrade, EpicStaff runs the published images of that release. The steps are different for an installation on your own computer and an installation on a server. For the two installations, see [How to install EpicStaff](How-to-Install-EpicStaff).

## Before you start

- Find the new release on the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page. Its tag looks like `vX.Y.Z`. Read its release notes.
- Make a backup of the Docker volumes of EpicStaff. When EpicStaff starts, it changes the database for the new release. You cannot go back to an earlier release.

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

## Upgrade EpicStaff on a server

On a server, EpicStaff already runs the published images of a release. `IMAGE_TAG` in `src/.env` names that release.

1. Open a terminal in the `EpicStaff` folder on the server.
2. Get the new release, as in step 2 above.
3. In `src/.env`, change `IMAGE_TAG` to the tag of the new release, for example `IMAGE_TAG=vX.Y.Z`.
4. Run the setup tool with production settings:

   ```bash
   docker run --rm -it --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/repo" -w /repo python:3.12.10-slim sh -c "pip install -q --user --disable-pip-version-check pyyaml==6.0.3 && python scripts/envtool.py --setup"
   ```

5. In the setup tool, choose `Add missing settings`. The tool makes the passwords and keys that the new settings need.
6. If you use the signed images of a release, verify the `docker-compose.yaml` of the new release and copy it to `src/docker-compose.yaml`.
7. Download the images of the release and start EpicStaff again:

   ```bash
   cd src
   docker compose pull
   docker compose up -d
   ```

Result: EpicStaff starts with the new release. It updates the database when it starts.

> Note: Always set `IMAGE_TAG` to a release tag on a server. Do not use `latest`.

> Note: If a setting is missing from `src/.env`, `docker compose` shows the name of the setting and does not start.

For the signed images, see [How to verify a release](https://github.com/EpicStaff/EpicStaff#how-to-verify-a-release) in the README of the repository.
