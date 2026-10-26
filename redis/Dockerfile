# base-redis: offizielles Redis 8 plus alle aktuellen Sicherheitsupdates.
FROM redis:8-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
