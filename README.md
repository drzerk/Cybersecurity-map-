# Homelab Security Map

Dieses Repository ist als sofort nutzbare GitHub-Dokumentation für ein Homelab mit Fokus auf Netzwerk, Security, DNS, Monitoring und Angriffs-/Abwehrmodell aufgebaut.

## Inhalt

- `docs/architecture.md` – Gesamtübersicht der Homelab-Architektur
- `docs/network-map.md` – Netzwerk-, VLAN- und Service-Sicht
- `docs/security-model.md` – Angriffsmodell, Defense Layers, DNS Security
- `docs/operations.md` – Monitoring, Backup, Logging, Betriebsablauf

## GitHub-Hinweis

GitHub rendert Mermaid-Diagramme direkt in Markdown-Dateien.  
Du musst also nichts installieren. Nach dem Upload ins Repository werden die Diagramme automatisch angezeigt.

## Empfohlene Verwendung

1. Repository in GitHub anlegen, z. B. `homelab-security-map`
2. Inhalt dieses Pakets in das Repo hochladen
3. README öffnen
4. Diagramme und Unterseiten direkt in GitHub ansehen

## Struktur

```text
homelab-security-map/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── network-map.md
│   ├── operations.md
│   └── security-model.md
└── assets/
    └── notes.txt
```

## Gesamtübersicht

```mermaid
flowchart TB
    Internet((Internet))
    Internet --> ISP[ISP / Modem]
    ISP --> Router
    Router --> Firewall
    Firewall --> VPN
    Firewall --> DMZ
    Firewall --> LAN
    Firewall --> Guest
    Firewall --> IoT
    Firewall --> Mgmt
    Firewall --> Cameras

    subgraph DMZ["DMZ"]
        ReverseProxy[Reverse Proxy]
        PublicDNS[Authoritative / Public DNS]
        MailRelay[Mail Relay]
        RemoteAccess[Remote Access Portal]
    end

    subgraph LAN["LAN / Trusted"]
        AdminPC[Admin PC]
        Workstation[Workstation]
        NAS[NAS / Storage]
        Hypervisor[Hypervisor]
        DockerHost[Docker Host]
        GitService[Gitea / Git]
        Docs[Wiki / Docs]
    end

    subgraph IoT["IoT VLAN"]
        HA[Home Assistant]
        Zigbee[Zigbee / MQTT]
        ESP[ESP Devices]
        Media[Smart TV / Media]
    end

    subgraph Mgmt["Management VLAN"]
        Switches[Managed Switches]
        APs[Access Points]
        UPS[UPS / PDU]
        OutOfBand[Out-of-Band / IPMI]
    end

    subgraph Cameras["Camera VLAN"]
        NVR[NVR]
        Cams[IP Cameras]
    end

    subgraph Services["Core Services"]
        DNS1[Internal DNS]
        DHCP[DHCP]
        LDAP[Directory / Auth]
        PKI[PKI / Certificates]
        Backup[Backup Server]
    end

    subgraph Monitoring["Monitoring / Logging"]
        Prom[Prometheus]
        Grafana[Grafana]
        Loki[Loki / Logs]
        SIEM[SIEM / Alerting]
        Uptime[Uptime Kuma]
    end

    subgraph AI["AI / Lab"]
        Ollama[Ollama]
        OpenWebUI[Open WebUI]
        GPU[GPU Node]
    end

    LAN --> Services
    LAN --> Monitoring
    LAN --> AI
    IoT --> HA
    Mgmt --> Monitoring
    Cameras --> NVR
    Services --> Monitoring
    ReverseProxy --> GitService
    ReverseProxy --> Docs
    ReverseProxy --> OpenWebUI
    Backup --> NAS
    Hypervisor --> DockerHost
    DockerHost --> GitService
    DockerHost --> Docs
```
