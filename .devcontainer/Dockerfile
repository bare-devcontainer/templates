FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:7427d0d57d07e7add6786b21f816162eca19301b24fef0204a1c25be447eba7a

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

