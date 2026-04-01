# cc-gateway-docker

Build and publish Docker images for [`motiful/cc-gateway`](https://github.com/motiful/cc-gateway)
to GitHub Container Registry.

## Overview

This repository follows the same idea as
[`yangchuansheng/rybbit-docker`](https://github.com/yangchuansheng/rybbit-docker):
keep the upstream application code in its original repository, and use a
separate GitHub repository to build and publish Docker images automatically.

The image published by this repository is:

```text
ghcr.io/yangchuansheng/cc-gateway
```

## Triggers

The workflow builds from the default branch of `motiful/cc-gateway` and runs:

- on manual dispatch from the Actions tab
- once per day on a schedule

## Published tags

Each successful build publishes multiple tags for traceability:

- `latest`
- `<package-version>`
- `<package-version>-<short-sha>`
- `sha-<git-sha>`
- `<branch-name>`
- `<build-timestamp>`

Example:

```text
ghcr.io/yangchuansheng/cc-gateway:latest
ghcr.io/yangchuansheng/cc-gateway:0.1.0
ghcr.io/yangchuansheng/cc-gateway:0.1.0-2679d0781f98
ghcr.io/yangchuansheng/cc-gateway:sha-2679d0781f98
```

## Usage

Pull the latest image:

```bash
docker pull ghcr.io/yangchuansheng/cc-gateway:latest
```

Run it with your own `config.yaml` mounted into the container:

```bash
docker run -d \
  --name cc-gateway \
  -p 8443:8443 \
  -v "$(pwd)/config.yaml:/app/config.yaml:ro" \
  ghcr.io/yangchuansheng/cc-gateway:latest
```

## Notes

- The workflow builds directly from the upstream `Dockerfile`.
- `motiful/cc-gateway` currently does not publish Git tags, so this repository
  uses the upstream `package.json` version plus commit SHA and timestamps.
- After the first push, you may need to set the GHCR package visibility to
  public if you want anonymous pulls.

## License

[MIT](./LICENSE)
