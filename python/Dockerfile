# base-python: Basis für alle Python-Projekte (Django, FastAPI, Skripte).
# Offizielles Image plus alle aktuellen Debian-Sicherheitsupdates.
FROM python:3.13-slim-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        libpq5 \
        tini \
        tzdata \
    && rm -rf /var/lib/apt/lists/*

# pip, setuptools und wheel bringen eigene CVEs mit; immer die neueste Version.
RUN pip install --no-cache-dir --upgrade pip setuptools wheel

RUN groupadd --gid 1000 app \
    && useradd --uid 1000 --gid app --create-home --shell /usr/sbin/nologin app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1
