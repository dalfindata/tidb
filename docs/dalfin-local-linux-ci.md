# Dalfin Local Linux CI

This document describes how to test the Dalfin Linux CI commands for `tidb`
locally on an Apple silicon Mac using `apple/container`.

## Goal

Use a local Ubuntu environment on macOS to validate the Linux CI command paths
before pushing workflow changes. The purpose is faster local iteration, not
perfect image parity with GitHub-hosted Ubuntu runners.

## Host setup

Start the `container` service:

```bash
container system start
container system status
```

Create an Ubuntu machine:

```bash
container machine create ubuntu:24.04 --name dalfin-ubuntu --cpus 4 --memory 8G
```

Open a shell:

```bash
container machine run -n dalfin-ubuntu
```

The default machine configuration mounts the macOS home directory read-write, so
the repo remains visible inside the machine under `/Users/<mac-user>/...`.

## Guest bootstrap

Inside Ubuntu, install the minimum packages used by the current Linux checks:

```bash
sudo apt-get update
sudo apt-get install -y build-essential curl git make
```

Install Go:

```bash
curl -LO https://go.dev/dl/go1.25.10.linux-arm64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.25.10.linux-arm64.tar.gz
export PATH=/usr/local/go/bin:$PATH
go version
```

Install Bazelisk because `make check-bazel-prepare` expects it:

```bash
go install github.com/bazelbuild/bazelisk@latest
export PATH=$HOME/go/bin:$PATH
bazelisk version
```

## Run the local Linux checks

```bash
cd /Users/<mac-user>/Claude/Projects/DalfinDB/_worktrees/tidb-ci/dalfin-local-linux-support
./tools/ci/dalfin-linux-build.sh
./tools/ci/dalfin-linux-sanity.sh
```

## Notes

- `dalfin-linux-build.sh` mirrors the current GitHub-hosted build job body.
- `dalfin-linux-sanity.sh` mirrors the current `check-bazel-prepare` path.
- Keep these scripts aligned with the workflow commands so the local Linux loop
  remains representative of the CI job logic.
