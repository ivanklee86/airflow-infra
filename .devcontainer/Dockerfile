# See here for image contents: https://github.com/microsoft/vscode-dev-containers/blob/main/containers/go/.devcontainer/Dockerfile
ARG BASE="debian-13"
FROM mcr.microsoft.com/devcontainers/base:${BASE}

# Setup
ENV GOTOOLCHAIN=auto

ENV HOME="/home/vscode"
WORKDIR /home/vscode

# Install standard packages
RUN apt-get update && \
        # General purpose tools
    apt-get install -y \
        # Python
        libsasl2-dev libldap2-dev libssl-dev libsnmp-dev libffi-dev \
        libncurses-dev libsqlite3-dev libbz2-dev libreadline-dev liblzma-dev tzdata tk-dev graphviz \
        # NVM
        wget nano git xdg-utils build-essential;

USER vscode

# Install Go
COPY --from=golang:1.25.4 /usr/local/go/ /usr/local/go/

ENV GOPATH=/home/vscode/go
ENV PATH=/usr/local/go/bin:$GOPATH/bin:/home/vscode/.local/bin:$PATH

# Install and configure Python
ENV UV_CACHE_DIR="/home/vscode/.uv_cache"
COPY --from=ghcr.io/astral-sh/uv:debian /usr/local/bin/uv /usr/local/bin
COPY --from=ghcr.io/astral-sh/uv:debian /usr/local/bin/uvx /usr/local/bin
ARG PYTHON_VERSION=3.14
RUN uv python install ${PYTHON_VERSION}
ENV UV_LINK_MODE=copy

# Install tools
# - Tools
RUN sh -c "$(curl --location https://taskfile.dev/install.sh)" -- -d
COPY --from=quay.io/argoproj/argocd /usr/local/bin/argocd /usr/local/bin

# - Golang
RUN go install github.com/hairyhenderson/gomplate/v4/cmd/gomplate@latest

# - Kubernetes
RUN curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

COPY --from=bitnami/kubectl /opt/bitnami/kubectl/bin/kubectl /usr/local/bin
COPY --from=alpine/helm /usr/bin/helm /usr/local/bin
COPY --from=derailed/k9s /bin/k9s /usr/local/bin

# - Claude Code
RUN curl -fsSL https://claude.ai/install.sh | bash
