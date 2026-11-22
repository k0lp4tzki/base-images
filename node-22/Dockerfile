# base-node-22: Basis für Projekte, die noch Node.js 22 (Maintenance-LTS) brauchen, z. B. Hermes.
# Offizielles Image plus alle aktuellen Debian-Sicherheitsupdates.
# Der Benutzer "node" (uid 1000) ist im offiziellen Image schon vorhanden.
FROM node:22-trixie-slim

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        tini \
        tzdata \
    && rm -rf /var/lib/apt/lists/*

# Das mitgelieferte npm hängt oft hinterher (z. B. brace-expansion, undici);
# die neueste npm-11-Version holt diese Fixes.
RUN npm install -g --no-fund --no-audit npm@11 \
    && npm cache clean --force
