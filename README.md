[README.md](https://github.com/user-attachments/files/33964957/README.md)
# Basis-Images

Eigene, vollständig gepatchte Basis-Images für alle Projekte. Jedes Image ist das
offizielle Image plus alle aktuellen Sicherheitsupdates. Gepatcht wird nur noch
hier, alle Projekte bauen darauf auf.

| Ordner | Image | Wofür |
|---|---|---|
| `python/` | `base-python` | Python 3.13: Django, FastAPI, Skripte |
| `node/` | `base-node` | Node.js 24 (LTS) |
| `go/` | `base-go` | Go 1.27, nur zum Kompilieren |
| `debian/` | `base-debian` | Laufzeit für fertige Programme (z. B. Go) |
| `postgres-16/`, `postgres-17/` | `base-postgres-16`, `base-postgres-17` | Datenbank |
| `redis/` | `base-redis` | Redis 8 |

Django, Flask usw. sind keine Images. Sie stehen in der `requirements.txt` des
Projekts und werden dort von Renovate aktuell gehalten.

## In Arcane einrichten

1. Dieses Repo in Arcane als Git-Sync-Projekt anlegen, mit
   `compose.arcane-build.yml`. Das Projekt gestoppt lassen, Auto-Redeploy aus.
2. Pro Ordner einen Image-Build anlegen (Build-Kontext = Ordner, Name wie in der
   Tabelle). Scan, Patch und Freigabe laufen wie bei deinen anderen Images.
3. Wenn Arcane geplante Builds kann: alle Images einmal pro Woche neu bauen.

## Automatische Updates

- Renovate (GitHub-App) prüft jeden Montag, ob die offiziellen Images neu gepatcht
  wurden. Wenn ja, öffnet es einen PR, der Build-Check läuft, und bei Grün wird
  automatisch gemergt. Arcane baut dann wie bei jedem Push.
- Versionssprünge (z. B. Python 3.14, PostgreSQL 18) kommen nie automatisch.
  Dafür legst du bei Bedarf einen neuen Ordner an.

## In einem Projekt benutzen

Im Dockerfile des Projekts statt `FROM python:3.13-slim`:

```dockerfile
FROM <deine-registry>/base-python:latest
```

Mit Renovate im Projekt wird daraus ein fester Stand (`@sha256:…`), und bei jedem
neuen Basis-Image kommt automatisch ein PR. Dafür im Projekt-Repo eine
`renovate.json` mit `{"extends": ["config:recommended", "docker:pinDigests"]}`.
