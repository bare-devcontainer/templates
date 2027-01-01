FROM ghcr.io/bare-devcontainer/debian:trixie@sha256:f65ec0ebc669c39ec698b723e9efcdc180d70dad38a0c739eeca2254a740b08d

USER root

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    export DEBIAN_FRONTEND=noninteractive \
      && apt-get update \
      && apt-get --no-install-recommends install -y skopeo

USER dev

