FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:520522a2d981edaf2b835fd0283cdfd4f5a45dbbc49ea865c64ac58a7563434b

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

