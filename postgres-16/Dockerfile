# base-postgres-16: offizielles PostgreSQL 16 plus alle aktuellen Sicherheitsupdates.
# Kleinere PostgreSQL-Updates (16.x) kommen über apt mit, die Hauptversion bleibt 16.
FROM postgres:16-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
