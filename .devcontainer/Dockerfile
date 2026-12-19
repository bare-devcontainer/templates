FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:bae63a331fcb8155dce153797864ba4212282805d53c8303c5903cbd0255b907

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

