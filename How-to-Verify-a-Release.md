<!-- page-type: setup -->
<!-- covers: .github/workflows/publish_release.yml, .github/workflows/build-and-push.yml, .github/scripts/build_release_bundle.py -->
This page shows how to check that the files and the images of an EpicStaff release are the files and images that EpicStaff published.

Each release of EpicStaff is signed. Verify a release before you install it on a server. You can check:

- The signature of the files of the release: the release bundle, `docker-compose.yaml` and `default.env.example`.
- The signature of each image.
- The software bill of materials (SBOM) of each image. It lists the software in the image.

The signatures apply only to the published images from `ghcr.io/epicstaff`. They do not apply to images that you build from the source, for example with `docker compose up --build`.

## How the signatures work

GitHub Actions signs each image and each file of a release with Sigstore cosign. It uses no private key. The certificate of each signature names the GitHub Actions file that made it:

- `build-and-push.yml` signs the images.
- `publish_release.yml` signs the files of the release.

The commands on this page accept only these two files. They also accept a release that started from a tag or from a manual start on a branch. Only a release makes signatures. Other starts of these files make no signature.

Verify the files first. `docker-compose.yaml` decides which images EpicStaff runs. A changed copy can point to an older image that has a correct signature.

## What the release page contains

- `epicstaff-vX.Y.Z.tar.gz`: the release bundle. It contains `INSTALL.md`, `src/docker-compose.yaml` with the digest of each image, the files that the containers use, and the setup tool.
- `docker-compose.yaml`: the same file as in the bundle.
- `default.env.example`: the file `src/.env.example` of the release. GitHub changes the name of the file when it puts the file on the release page. The content does not change.
- A `.sigstore.json` file for each of these three files. It holds the signature.

## Before you start

- Install [cosign](https://github.com/sigstore/cosign).
- To read an SBOM, install `jq`.
- From the [Releases](https://github.com/EpicStaff/EpicStaff/releases) page, download the files of the release and their `.sigstore.json` files.

## Verify the files of the release

1. Open a terminal in the folder with the downloaded files.
2. Verify `docker-compose.yaml`:

   ```bash
   cosign verify-blob \
     --bundle docker-compose.yaml.sigstore.json \
     --certificate-identity-regexp "^https://github.com/EpicStaff/EpicStaff/\.github/workflows/publish_release\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/.+)$" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     docker-compose.yaml
   ```

3. Verify `default.env.example`. Use the same command with `default.env.example.sigstore.json` and `default.env.example`.
4. If you install from the release bundle, verify the bundle. Replace `vX.Y.Z` with the tag of the release:

   ```bash
   cosign verify-blob \
     --bundle epicstaff-vX.Y.Z.tar.gz.sigstore.json \
     --certificate-identity-regexp "^https://github.com/EpicStaff/EpicStaff/\.github/workflows/publish_release\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/release/v[0-9]+\.[0-9]+\.([0-9]+|x))$" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     epicstaff-vX.Y.Z.tar.gz
   ```

Result: cosign shows `Verified OK` for each file.

> Note: A changed file fails the check. This includes a `docker-compose.yaml` that points to the images of a different release.

> Note: The check of the release bundle is stricter. The bundle contains the setup tool and start-up scripts that run as root in the containers. So the check accepts only a release tag or a `release/` branch.

## Verify an image

1. In `docker-compose.yaml`, find the `image:` line of the service, for example `django_app`. It ends with `@sha256:` and a digest.
2. Run this command. Replace the image with the value of the `image:` line:

   ```bash
   cosign verify \
     --certificate-identity-regexp "^https://github.com/EpicStaff/EpicStaff/\.github/workflows/build-and-push\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/.+)$" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     ghcr.io/epicstaff/django_app@sha256:<digest-from-compose-file>
   ```

3. To verify all images at once, run this command in the folder of `docker-compose.yaml`:

   ```bash
   grep -oE 'ghcr\.io/epicstaff/[^"[:space:]]+@sha256:[0-9a-f]{64}' docker-compose.yaml | sort -u | while read -r image; do
     cosign verify \
       --certificate-identity-regexp "^https://github.com/EpicStaff/EpicStaff/\.github/workflows/build-and-push\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/.+)$" \
       --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
       "$image" > /dev/null && echo "OK $image" || echo "FAILED $image"
   done
   ```

Result: cosign shows the details of the signature. If the signature is not correct, cosign shows an error. The command for all images shows `OK` or `FAILED` for each image.

## Read the SBOM of an image

1. Run this command. Replace the image with the value of the `image:` line:

   ```bash
   cosign verify-attestation \
     --type spdxjson \
     --certificate-identity-regexp "^https://github.com/EpicStaff/EpicStaff/\.github/workflows/build-and-push\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/.+)$" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     ghcr.io/epicstaff/django_app@sha256:<digest-from-compose-file> \
     | jq -r '.payload | @base64d | fromjson | .predicate' > django_app.spdx.json
   ```

Result: the file `django_app.spdx.json` contains the SBOM of the image in the SPDX format.

Next, [install EpicStaff](How-to-Install-EpicStaff) from the verified files.
