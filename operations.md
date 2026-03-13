# Operations

## Betriebsmodell

```mermaid
flowchart TB
    Source[Config / Compose / IaC] --> Deploy[Deploy]
    Deploy --> Services[Services Running]
    Services --> Observe[Observe]
    Observe --> Alert[Alert]
    Alert --> Investigate[Investigate]
    Investigate --> Fix[Fix]
    Fix --> Source
```

## Monitoring-Stack

- Prometheus für Metriken
- Grafana für Dashboards
- Loki oder Syslog für Logs
- Uptime Kuma für Verfügbarkeitschecks
- SIEM / Alerting für Sicherheitsereignisse

## Backup-Strategie

- Konfigurationen exportieren
- Docker Volumes sichern
- Datenbanken applikationskonsistent sichern
- NAS-Snapshots nutzen
- Offsite-Kopie oder Offline-Medium vorhalten

## Change-Management im Kleinen

- Änderungen zuerst dokumentieren
- neue Services zunächst intern testen
- dann Reverse Proxy, Auth und Monitoring ergänzen
- erst danach extern veröffentlichen
