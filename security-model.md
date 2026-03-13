# Security Model

## Angriffs- und Abwehrsicht

```mermaid
flowchart LR
    Recon[Reconnaissance] --> Scan[Scanning]
    Scan --> Enum[Enumeration]
    Enum --> Exploit[Exploitation]
    Exploit --> PrivEsc[Privilege Escalation]
    PrivEsc --> Persist[Persistence]
    Persist --> Lateral[Lateral Movement]
    Lateral --> Exfil[Data Exfiltration]

    Recon --> Def1[Exposure Reduction]
    Scan --> Def2[Firewall / IDS]
    Enum --> Def3[Segmentation]
    Exploit --> Def4[Patching / Hardening]
    PrivEsc --> Def5[Least Privilege / MFA]
    Persist --> Def6[EDR / Logging]
    Lateral --> Def7[East-West Controls]
    Exfil --> Def8[DNS Monitoring / Egress Filtering]
```

## DNS-Security-Fokus

```mermaid
flowchart TB
    Client[Client] --> Resolver[Internal DNS Resolver]
    Resolver --> InternetDNS[External DNS]
    Resolver --> Logs[DNS Logs]
    Logs --> Analytics[Anomaly Detection]
    Analytics --> Alert[Alerting]
    Alert --> Response[Contain / Block / Investigate]

    Malware[Malware / Beaconing] --> Resolver
    Insider[Insider Exfiltration] --> Resolver
```

## Defense Layers

| Layer | Ziel |
|---|---|
| Firewall | Eingrenzung von Nord-Süd-Verkehr |
| VLAN / Segmentation | Begrenzung von Seitwärtsbewegungen |
| Reverse Proxy | gezielte Veröffentlichung von Diensten |
| VPN + MFA | abgesicherter Fernzugriff |
| Patch Management | Schwachstellenfenster reduzieren |
| DNS Monitoring | Exfiltration, Tunneling, Beaconing erkennen |
| Logging / SIEM | Korrelation und Reaktion |
| Backups | Wiederherstellung nach Vorfall |

## Praktische Regeln

- keine Portfreigaben direkt auf interne Dienste ohne Reverse Proxy oder VPN
- keine IoT- oder Kamera-Netze mit vollem Zugriff auf das Trusted LAN
- Admin-Zugriffe nur aus dediziertem Management-Kontext
- MFA für externe Zugriffe und privilegierte Konten
- DNS-, Proxy- und Auth-Logs zentral sammeln
- Restore-Tests für Backups regelmäßig durchführen
