# Architektur

Diese Seite beschreibt die logische Gesamtarchitektur des Homelabs.

## Designziele

- saubere Trennung von Vertrauenszonen
- Dienste klar über Reverse Proxy oder VPN veröffentlichen
- internes DNS, Logging und Monitoring zentralisieren
- Management-Zugriffe vom Produktivnetz trennen
- Backups unabhängig von Produktivdiensten halten

## Zonenmodell

```mermaid
flowchart LR
    Internet((Internet)) --> Perimeter[Perimeter]
    Perimeter --> DMZ[DMZ]
    Perimeter --> Trusted[Trusted LAN]
    Perimeter --> Guest[Guest VLAN]
    Perimeter --> IoT[IoT VLAN]
    Perimeter --> Mgmt[Management VLAN]
    Perimeter --> Cam[Camera VLAN]

    Trusted --> Services[Core Services]
    Trusted --> Apps[Internal Apps]
    Mgmt --> Infra[Switches / APs / Hypervisor]
    IoT --> HA[Home Assistant / MQTT]
    Cam --> NVR[NVR]
```

## Service-Ebenen

```mermaid
flowchart TB
    Users[Users] --> Access[Access Layer]
    Access --> Proxy[Reverse Proxy / VPN]
    Proxy --> Apps[Apps / Services]
    Apps --> Data[Databases / Storage]
    Data --> Backup[Backup / Restore]
    Apps --> Obs[Monitoring / Logging]
    Proxy --> Auth[SSO / MFA / Directory]
```

## Grundsätze

- öffentlich erreichbare Dienste gehören in die DMZ oder hinter einen strikt konfigurierten Reverse Proxy
- IoT-Geräte dürfen nicht frei ins Trusted LAN sprechen
- Kameras und NVR idealerweise in eigenem Segment
- Monitoring und Logging müssen segmentübergreifend, aber kontrolliert erreichbar sein
- Backups müssen offline oder logisch getrennt vorgehalten werden
