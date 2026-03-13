# Netzwerk- und Service-Map

## Beispiel-Zuordnung

| Zone | Typische Inhalte |
|---|---|
| WAN | ISP, Modem, Internet |
| Perimeter | Router, Firewall, VPN |
| DMZ | Reverse Proxy, Remote Access, öffentliche Dienste |
| Trusted LAN | Clients, Server, NAS, Docker |
| IoT | Home Assistant, MQTT, Zigbee, ESP |
| Management | Switches, Access Points, IPMI, USV |
| Camera | NVR, Kameras |
| Guest | isolierte Clients ohne Seitwärtszugriff |

## VLAN-Logik

```mermaid
flowchart TB
    Firewall[Firewall]
    Firewall --> VLAN10[VLAN 10 - Trusted]
    Firewall --> VLAN20[VLAN 20 - Servers]
    Firewall --> VLAN30[VLAN 30 - IoT]
    Firewall --> VLAN40[VLAN 40 - Guest]
    Firewall --> VLAN50[VLAN 50 - Management]
    Firewall --> VLAN60[VLAN 60 - Cameras]

    VLAN10 --> PC[Admin / Workstation]
    VLAN20 --> NAS[NAS]
    VLAN20 --> Docker[Docker Host]
    VLAN20 --> DNS[DNS / DHCP]
    VLAN30 --> HA[Home Assistant]
    VLAN30 --> MQTT[MQTT Broker]
    VLAN40 --> Phone[Guest Clients]
    VLAN50 --> SW[Managed Switch]
    VLAN50 --> AP[Access Point]
    VLAN50 --> IPMI[IPMI / iDRAC / iLO]
    VLAN60 --> NVR[NVR]
    VLAN60 --> CAM[IP Cameras]
```

## Service-Beziehungen

```mermaid
flowchart LR
    User[User / Browser] --> Proxy[Reverse Proxy]
    Proxy --> Nextcloud[Nextcloud]
    Proxy --> Gitea[Gitea]
    Proxy --> Paperless[Paperless]
    Proxy --> Jellyfin[Jellyfin]
    Proxy --> OpenWebUI[Open WebUI]

    Nextcloud --> DB[(DB)]
    Paperless --> DB
    Gitea --> DB
    DB --> Backup[Backup]
    Nextcloud --> NAS[NAS]
    Jellyfin --> NAS
```

## DNS- und DHCP-Bausteine

- interner Resolver für Clients und Server
- lokale Zonen für Homelab-Hostnamen
- DHCP-Reservierungen für Infrastruktur
- Split-DNS für interne vs. externe Auflösung
- DNS-Logs für Erkennung auffälliger Abfragen
