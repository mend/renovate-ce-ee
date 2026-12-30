![Mend Renovate banner](https://app.renovatebot.com/images/whitesource_renovate_660_220.jpg)

# Mend Renovate Community and Enterprise Editions

This repository contains documentation, release notes and an issue tracker for Mend Renovate Community Edition (Renovate CE) and Mend Renovate Enterprise Edition (Renovate EE).

## Documentation

Please view [the Markdown docs in this repository](https://github.com/mend/renovate-ce-ee/tree/main/docs).

## Download

### Helm charts

The Helm charts are available from the `https://mend.github.io/renovate-ce-ee` Helm repository:

| Edition | Chart | Source |
| --- | --- | --- |
| Renovate CE | `mend-renovate-ce-ee/mend-renovate-ce` | [helm-charts/mend-renovate-ce](helm-charts/mend-renovate-ce) |
| Renovate EE | `mend-renovate-ce-ee/mend-renovate-enterprise-edition` | [helm-charts/mend-renovate-ee](helm-charts/mend-renovate-ee) |

See [the Helm installation guide](docs/installation-helm.md) for details.

### Prebuilt Docker images

Mend Renovate CE/EE Docker images are available from GitHub Container Registry and Docker Hub:

| Image | GitHub Container Registry | Docker Hub |
| --- | --- | --- |
| Renovate CE | [ghcr.io/mend/renovate-ce](https://ghcr.io/mend/renovate-ce) | [mend/renovate-ce](https://hub.docker.com/r/mend/renovate-ce) |
| Renovate EE server | [ghcr.io/mend/renovate-ee-server](https://ghcr.io/mend/renovate-ee-server) | [mend/renovate-ee-server](https://hub.docker.com/r/mend/renovate-ee-server) |
| Renovate EE worker | [ghcr.io/mend/renovate-ee-worker](https://ghcr.io/mend/renovate-ee-worker) | [mend/renovate-ee-worker](https://hub.docker.com/r/mend/renovate-ee-worker) |
| Renovate web server | [ghcr.io/mend/renovate-web-server](https://ghcr.io/mend/renovate-web-server) | [mend/renovate-web-server](https://hub.docker.com/r/mend/renovate-web-server) |

### Build the images yourself

Starting with release 16.2.0, you can build the images yourself from the archive attached to each [release](https://github.com/mend/renovate-ce-ee/releases).
See [Release assets](assets/README.md) for details.

## License

Use of Mend Renovate CE/EE is bound by [Mend's Terms of Service](https://www.mend.io/terms-of-service/).
You can request a license key by submitting the form at [https://www.mend.io/renovate-community/](https://www.mend.io/renovate-community/).

The documentation and examples in this repository are MIT-licensed.

## Usage

Please see the `docs/` and `examples/` directories within this repository.
