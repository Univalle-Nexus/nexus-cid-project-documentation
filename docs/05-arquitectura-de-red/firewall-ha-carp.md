# Arquitectura de firewalls redundantes (CARP / pfsync / XMLRPC)

```mermaid
flowchart LR
    subgraph FW1["CID-FW1 (MASTER)\nadvskew 0, preempt 1"]
        FW1S["WAN em5: 10.20.0.10\nSYNC em0: 10.0.99.1\nLAN em1 (VLAN10): 10.0.10.2\nSRV em2 (VLAN20): 10.0.20.2\nDMZ em3 (VLAN30): 10.0.30.2\nGESTION em4 (VLAN40): 10.0.40.2\n\nServicios: OpenVPN / FreeRADIUS (MFA TOTP)\nKea DHCP primary | Suricata IDS 7.0.8\nNTP | SSH | GUI HTTPS"]
    end

    subgraph SYNC["Red SYNC 10.0.99.0/24 (em0)"]
        direction TB
        PFSYNC["pfsync (sincronización de estados) - syncok 1"]
        XMLRPC["XMLRPC (sincronización de configuración)"]
    end

    subgraph FW2["CID-FW2 (BACKUP)\nadvskew 100, preempt 1"]
        FW2S["WAN em5: 10.20.0.11\nSYNC em0: 10.0.99.2\nLAN em1 (VLAN10): 10.0.10.3\nSRV em2 (VLAN20): 10.0.20.3\nDMZ em3 (VLAN30): 10.0.30.3\nGESTION em4 (VLAN40): 10.0.40.3\n\nServicios: Kea standby (sin VPN/RADIUS)\nSuricata IDS 7.0.8 | NTP | SSH | GUI HTTPS"]
    end

    FW1 <-->|"pfsync + XMLRPC"| SYNC
    SYNC <-->|"pfsync + XMLRPC"| FW2

    subgraph VIPS["Direcciones virtuales compartidas (CARP)"]
        V1["VHID 1 | WAN em5 | VIP 10.20.0.12 | MASTER FW1 / BACKUP FW2"]
        V2["VHID 10 | LAN em1 | VIP 10.0.10.1 | MASTER FW1 / BACKUP FW2"]
        V3["VHID 20 | SERVIDORES em2 | VIP 10.0.20.1 | MASTER FW1 / BACKUP FW2"]
        V4["VHID 30 | DMZ em3 | VIP 10.0.30.1 | MASTER FW1 / BACKUP FW2"]
        V5["VHID 40 | GESTIÓN em4 | VIP 10.0.40.1 | MASTER FW1 / BACKUP FW2"]
    end

    FW1 --- VIPS
    FW2 --- VIPS
```

## Servicios y continuidad

| Elemento | Detalle (según el diagrama) |
|---|---|
| HA | CARP activo/pasivo, preempt 1, demotion 0, 6 interfaces por nodo |
| FW1 | MASTER, advskew 0, OpenVPN/FreeRADIUS (MFA TOTP), Kea DHCP primary, Suricata IDS 7.0.8 |
| FW2 | BACKUP, advskew 100, Kea standby, sin VPN/RADIUS, Suricata IDS 7.0.8 |
| Sincronización | XMLRPC (configuración) + pfsync (estados, syncok 1) por red SYNC 10.0.99.0/24 |
| Continuidad comprobada | Failover CARP y reversión; pfsync syncok 1; estados TCP/NFS preservados; DHCP HA |
