# base-go: Build-Image für Go-Projekte (nur zum Kompilieren).
# Das fertige Programm läuft danach in base-debian, siehe ../debian.
FROM golang:1.27-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        git \
        tzdata \
    && rm -rf /var/lib/apt/lists/*

ENV CGO_ENABLED=0
