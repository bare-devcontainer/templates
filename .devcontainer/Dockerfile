FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:f5e3f7cf9edad2458406dd855b2ce63a5d1058a553ff59ab985f9a3b42989b12

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

