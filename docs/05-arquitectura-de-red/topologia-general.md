# Topología general del laboratorio CID

```mermaid
flowchart TB
    subgraph VPNR["VPN Remota (10.0.50.0/24)"]
        ADMIN["Administrador remoto\nOpenVPN UDP 1194\nMFA FreeRADIUS (TOTP)\nSolo en CID-FW1"]
    end

    subgraph WAN["WAN de laboratorio (10.20.0.0/24)"]
        VIPWAN["VIP CARP WAN: 10.20.0.12"]
        FW1["CID-FW1 (MASTER)\nWAN 10.20.0.10\npfSense CE 2.7.2\nadvskew 0\nOpenVPN + FreeRADIUS TOTP\nKea primary | Suricata IDS\nNTP | SSH | GUI HTTPS"]
        FW2["CID-FW2 (BACKUP)\nWAN 10.20.0.11\npfSense CE 2.7.2\nadvskew 100\nKea standby | sin OpenVPN/RADIUS\nSuricata IDS | NTP | SSH | GUI HTTPS"]
        VIPWAN --- FW1
        VIPWAN --- FW2
        FW1 <-->|"SYNC 10.0.99.0/24\n(pfsync + XMLRPC)\nFW1 10.0.99.1 / FW2 10.0.99.2"| FW2
    end

    ADMIN -->|"OpenVPN UDP 1194\ntúnel MFA"| FW1

    subgraph VLAN10["VLAN 10 Usuarios (10.0.10.0/24) - GW/VIP 10.0.10.1"]
        CLI1["cli1 (10.0.10.20)\nEstación de prueba\nSalida controlada\nDHCP :100-250 (120 usuarios)"]
    end

    subgraph VLAN20["VLAN 20 Servidores (10.0.20.0/24) - GW/VIP 10.0.20.1"]
        SRV1["CID-SRV1 (10.0.20.5)\nMySQL 9.7.4 primario\nBIND primario\nKea primary"]
        SRV2["CID-SRV2 (10.0.20.6)\nMySQL 9.7.4 réplica\nBIND secundario\nKea standby"]
        NAS["CID-NAS TrueNAS (10.0.20.7)\nPool ZFS | snapshots\nNFS 2049 / SMB3"]
        SRV1 <-->|"Replicación MySQL GTID + TLS"| SRV2
    end

    subgraph VLAN30["VLAN 30 DMZ (10.0.30.0/24) - GW/VIP 10.0.30.1"]
        VIPWEB["VIP Portal: 10.0.30.10 (keepalived)"]
        WEB1["CID-WEB1 (10.0.30.5)\nNginx | keepalived\nPortal web"]
        WEB2["CID-WEB2 (10.0.30.6)\nNginx | keepalived\nPortal web"]
        VIPWEB --- WEB1
        VIPWEB --- WEB2
    end

    subgraph VLAN40["VLAN 40 Gestión (10.0.40.0/24) - GW/VIP 10.0.40.1"]
        MGMT["CID-MGMT (10.0.40.5)\nDNS | Nagios\nrsyslog central | FIM\nFreeRADIUS (gestión)"]
    end

    FW1 --- VLAN10
    FW1 --- VLAN20
    FW1 --- VLAN30
    FW1 --- VLAN40
    FW2 -. respaldo .- VLAN10
    FW2 -. respaldo .- VLAN20
    FW2 -. respaldo .- VLAN30
    FW2 -. respaldo .- VLAN40

    WEB1 -->|"NFS 2049"| NAS
    WEB2 -->|"NFS 2049"| NAS
```

## Reglas de flujo (resumen de la topología)

| Flujo | Acción |
|---|---|
| VLAN 10 -> VLAN 30 portal (HTTPS 443) / DNS (53) | PERMITIDO |
| VLAN 10 -> VLAN 20 MySQL 3306 | BLOQUEADO / DENEGADO |
| VLAN 10 -> VLAN 40 gestión | DENEGADO |
| VLAN 20 -> VLAN 30 (salvo DNS) | RESTRINGIDO |
| VLAN 20 -> VLAN 40 (solo DNS) | RESTRINGIDO |
| VLAN 30 -> VLAN 20 NFS 2049 | PERMITIDO |
| VLAN 30 -> VLAN 20 MySQL 3306 | BLOQUEADO |
| VLAN 40 -> VLAN 20 / VLAN 30 (ADMINISTRACION) | PERMITIDO (admin) |
| Política por defecto | DENEGAR (Default-Deny) |

## Direccionamiento

| Subred | Gateway/VIP | Host | IP | Rol / servicios |
|---|---|---|---|---|
| WAN | VIP 10.20.0.12 | CID-FW1 | 10.20.0.10 | pfSense HA (MASTER) |
| WAN | VIP 10.20.0.12 | CID-FW2 | 10.20.0.11 | pfSense HA (BACKUP) |
| VLAN 10 Usuarios (10.0.10.0/24) | 10.0.10.1 | cli1 | 10.0.10.20 | Cliente de pruebas / estación admin; 120 usuarios DHCP |
| VLAN 20 Servidores (10.0.20.0/24) | 10.0.20.1 | CID-SRV1 | 10.0.20.5 | MySQL primario, Kea primary, BIND9 |
| VLAN 20 Servidores | 10.0.20.1 | CID-SRV2 | 10.0.20.6 | MySQL réplica, Kea standby, BIND9 secundario |
| VLAN 20 Servidores | 10.0.20.1 | CID-NAS (TrueNAS) | 10.0.20.7 | TrueNAS SCALE, NFS 2049, ZFS |
| VLAN 30 DMZ (10.0.30.0/24) | 10.0.30.1 | CID-WEB1 | 10.0.30.5 | Nginx, keepalived, portal |
| VLAN 30 DMZ | 10.0.30.1 | CID-WEB2 | 10.0.30.6 | Nginx, keepalived, portal |
| VLAN 30 DMZ | VIP 10.0.30.10 | keepalived | 10.0.30.10 | VIP portal web |
| VLAN 40 Gestión (10.0.40.0/24) | 10.0.40.1 | CID-MGMT | 10.0.40.5 | DNS, Nagios, rsyslog, AIDE/FIM |
| VPN remota | — | OpenVPN pool | 10.0.50.0/24 | Túnel OpenVPN UDP 1194 (solo FW1) |
| SYNC HA | — | FW1/FW2 | 10.0.99.1 / 10.0.99.2 | pfsync + XMLRPC |

Notas: tráfico inter-VLAN inspeccionado por el par pfSense (gateway redundante VIP .1 por VLAN). Entorno consolidado en un único hipervisor (VirtualBox) simulando la red WAN en 10.20.0.0/24. La VPN remota está configurada exclusivamente en CID-FW1 (Master) con autenticación MFA basada en FreeRADIUS TOTP.
