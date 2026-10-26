# base-postgres-17: offizielles PostgreSQL 17 plus alle aktuellen Sicherheitsupdates.
# Kleinere PostgreSQL-Updates (17.x) kommen über apt mit, die Hauptversion bleibt 17.
FROM postgres:17-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
