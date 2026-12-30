# Release assets

Starting with release 16.2.0, each release has a `renovate-ce-ee-<version>.tar.gz` archive attached.
It contains the Dockerfiles and proprietary build artifacts needed to build the Mend Renovate CE and EE images yourself, instead of using the images we publish.

This directory holds a small set of source files from each release, so that changes between releases are easy to review as a normal Git diff.

> [!NOTE]
> You cannot build the images from this directory alone.
> Download the archive from the release and follow the `README.md` inside it.


The files are synced automatically for each release, so do not edit them here.

## Compare releases

Each sync is a single commit, so the history of this directory shows what changed in each release:

```sh
git log -p -- assets
```
