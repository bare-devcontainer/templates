FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:2c1cac6bf04970776a82fce9771dca649a99305435f4d08d877ff2f2826b4cee

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

