# Monitoreo, registro centralizado e integridad (CID-MGMT)

```mermaid
flowchart TB
    subgraph FUENTES["Fuentes de logs / monitoreo"]
        FW["CID-FW1 / FW2\nsyslog remoto"]
        SRV["SRV1 / SRV2\nBIND, MySQL, sistema"]
        WEB["WEB1 / WEB2\nNginx, Keepalived, sistema"]
        NAS["TrueNAS\nNO envía logs al colector"]
        CLI["Wazuh/clientes pruebas\nDHCP y acceso"]
    end

    subgraph MGMT["CID-MGMT (10.0.40.5)"]
        RSYS["rsyslog 514 UDP/TCP\n/var/log/cid-central/*/remote.log\nAuditoría de escritura con auditd"]
        NAG["Nagios Core 4.4.6\n8 hosts | 39 servicios | 190 comandos\n5 checks MySQL HARD OK\nWEB2 HTTPS WARNING abierto\nWEB2 NFS CRITICAL abierto"]
        AIDE["AIDE 0.19.3\nBase + checker + alertas\n588 entradas, rc=0, estado OK (14-dic-2026)\nTimer cada 15 min\nMonitor remoto SSH+SHA-256"]
        MAIL["Postfix -> Gmail SMTP TLS\nCorreo de alerta (status=sent)"]
        DNS["AdGuard DNS / panel :3001"]
        TIME["chrony / NTP sincronizado"]
    end

    FW -->|"syslog"| RSYS
    SRV -->|"syslog"| RSYS
    WEB -->|"syslog"| RSYS
    CLI -->|"DHCP/acceso"| RSYS
    NAS -. "sin envío de logs" .-> RSYS
    RSYS --> NAG
    NAG --> MAIL
    AIDE --> MAIL
```

## Observabilidad e integridad

| Área | Detalle |
|---|---|
| Nagios | Nagios Core 4.4.6, 8 hosts, 39 servicios, 190 comandos, 5 checks MySQL HARD OK |
| Alertas abiertas | WEB2 HTTPS WARNING abierto; WEB2 NFS CRITICAL abierto; correo de alerta con status=sent |
| Integridad | AIDE en CID-MGMT: 588 entradas, rc=0, estado OK (14-dic-2026); timer cada 15 min; monitor remoto SSH+SHA-256 |
| Tiempo | Correlación SRV1-MGMT < 1 s; TrueNAS en zona PST registrada; chrony/NTP sincronizado |

## Limitaciones

- Nagios no monitorea `Seconds_Behind_Source` ni el rol de MySQL.
- Logs sin TLS ni firma; un solo canal de notificación.
- TrueNAS fuera del colector central.
