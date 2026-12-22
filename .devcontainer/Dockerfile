FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:e554c4110afbcc412c1ed68bca4cfb87f08a6d72ba41b15812ff0a1f65673be7

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

