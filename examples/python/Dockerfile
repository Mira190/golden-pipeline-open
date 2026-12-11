# syntax=docker/dockerfile:1
# Base image pinned by digest; Dependabot (docker ecosystem) proposes updates.
FROM python:3.13-slim-bookworm@sha256:f0fa218d5b06f9b9235024fa061cde2cb141f726de52134471053d2d9b5324a3
# Pull Debian security fixes the base image does not carry yet (the image scan gates on them).
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY src/pricing ./pricing
USER 10001
ENTRYPOINT ["python", "-m", "pricing"]
