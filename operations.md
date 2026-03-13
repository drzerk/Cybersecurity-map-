# Operations

## Betriebsfluss

```mermaid
flowchart TB
    Plan[Planung] --> Deploy[Deployment]
    Deploy --> Validate[Test / Validation]
    Validate --> Monitor[Monitoring]
    Monitor --> Alert[Alerting]
    Alert --> Investigate[Analyse]
    Investigate --> Fix[Behebung]
    Fix --> Document[Doku aktualisieren]
    Document --> Plan
```

## Stack

| Bereich | Tools |
|---|---|
| Reverse Proxy | Traefik, Nginx Proxy Manager, Caddy |
| Auth | Authelia, Authentik, LDAP |
| Monitoring | Prometheus, Grafana, Uptime Kuma |
| Logging | Loki, Syslog, Wazuh |
| Backup | Proxmox Backup, Restic, Borg |
| Storage | NAS, ZFS, Snapshots |
| AI | Ollama, Open WebUI |

## Backup-Fluss

```mermaid
flowchart LR
    Apps[Apps / DB / Volumes] --> Snap[Snapshots]
    Apps --> Backup[Backup Job]
    Backup --> NAS[NAS]
    NAS --> Offsite[Offsite Copy]
    Backup --> Verify[Restore Test]
```

## Change-Regeln

- neue Dienste zuerst intern testen
- danach Auth + Reverse Proxy + DNS ergänzen
- dann Monitoring + Backup anbinden
- erst ganz am Ende extern veröffentlichen
