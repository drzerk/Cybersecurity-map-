# Architektur

## Zielbild

Das Homelab ist in getrennte Sicherheitszonen aufgeteilt. Öffentliche Dienste werden entweder:
- über VPN bereitgestellt oder
- über einen Reverse Proxy mit vorgeschalteter Authentifizierung.

## Architektur-Ebenen

```mermaid
flowchart TB
    Users[Benutzer] --> Access[Zugriffsebene]
    Access --> Edge[Router / Firewall / VPN]
    Edge --> Publish[Reverse Proxy / Auth]
    Publish --> Apps[Anwendungen]
    Apps --> Data[Daten / Storage]
    Apps --> Observe[Monitoring / Logging]
    Data --> Backup[Backup / Restore]
```

## Vertrauenszonen

```mermaid
flowchart LR
    Internet((Internet)) --> Perimeter[Perimeter]
    Perimeter --> DMZ[DMZ]
    Perimeter --> Trusted[Trusted]
    Perimeter --> Servers[Servers]
    Perimeter --> IoT[IoT]
    Perimeter --> Guest[Guest]
    Perimeter --> Mgmt[Management]
    Perimeter --> Cam[Cameras]

    Mgmt --> Infra[Switches / AP / IPMI]
    Servers --> Storage[NAS / Backups]
    Servers --> Apps[Apps / Containers]
    IoT --> HA[Home Assistant]
    Cam --> NVR[NVR]
```

## Veröffentlichungsregeln

- Admin-Oberflächen nicht direkt ins Internet
- Externe Zugriffe bevorzugt per VPN
- Öffentlich erreichbare Webdienste nur über Reverse Proxy
- SSO/MFA für sensible Dienste
- Trennung von Produktiv- und Managementzugriff
