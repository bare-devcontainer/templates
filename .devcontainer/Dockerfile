FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:468b3c4e37d12f52177867eda2cf7e406c3f9a1315dbeb2ee738973cb0bb886b

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

