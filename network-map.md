# Netzwerk-Map

## Beispiel-VLANs

| VLAN | Zweck | Beispiele |
|---|---|---|
| 10 | Trusted | Admin-PC, Laptop |
| 20 | Server | Proxmox, Docker, NAS |
| 30 | IoT | Home Assistant, MQTT, ESP |
| 40 | Gäste | Smartphones, Besucher |
| 50 | Management | Switch, AP, IPMI |
| 60 | Kameras | NVR, IP-Cams |
| 70 | DMZ | Reverse Proxy, Bastion |

## Layer-2 / Layer-3 Sicht

```mermaid
flowchart TB
    WAN[WAN] --> FW[Firewall]
    FW --> SWCORE[Core Switch]
    SWCORE --> AP1[AP 1]
    SWCORE --> AP2[AP 2]
    SWCORE --> HYP[Hypervisor]
    SWCORE --> NAS[NAS]
    SWCORE --> NVR[NVR]
    SWCORE --> MGMT[Mgmt Ports]

    FW --> VLAN10[VLAN 10 Trusted]
    FW --> VLAN20[VLAN 20 Server]
    FW --> VLAN30[VLAN 30 IoT]
    FW --> VLAN40[VLAN 40 Guest]
    FW --> VLAN50[VLAN 50 Mgmt]
    FW --> VLAN60[VLAN 60 Cameras]
    FW --> VLAN70[VLAN 70 DMZ]
```

## Service-Map

```mermaid
flowchart LR
    Browser[Browser / Client] --> DNS[Internal DNS]
    Browser --> Proxy[Reverse Proxy]
    Proxy --> Auth[SSO]
    Proxy --> NC[Nextcloud]
    Proxy --> GIT[Gitea]
    Proxy --> DOCS[Wiki]
    Proxy --> PW[Vaultwarden]
    Proxy --> AI[Open WebUI]

    NC --> DB1[(Postgres)]
    GIT --> DB2[(Postgres / SQLite)]
    DOCS --> DB3[(MariaDB)]
    PW --> DB4[(SQLite)]
    AI --> OLL[Ollama]
    OLL --> GPU[GPU Node]
```

## Namensauflösung

- interner DNS für lokale Hostnamen
- DHCP-Reservierungen für Infrastruktur
- eigene Zone für Homelab-Dienste
- Split DNS für interne und externe Ziele
- DNS-Logs für spätere Analyse
