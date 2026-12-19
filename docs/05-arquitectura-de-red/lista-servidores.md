# Inventario de servidores y hosts (laboratorio CID)

| # | Hostname | Rol | Zona / VLAN | IP | Tecnologías principales |
|---:|---|---|---|---|---|
| 1 | CID-FW1 | Firewall perimetral (MASTER) | WAN / VLAN10/20/30/40 / SYNC | 10.20.0.10 (WAN), 10.0.99.1 (SYNC) | pfSense CE 2.7.2, CARP advskew 0, Kea DHCP primary, OpenVPN, FreeRADIUS (MFA TOTP), Suricata IDS 7.0.8, NTP, SSH, GUI HTTPS |
| 2 | CID-FW2 | Firewall perimetral (BACKUP) | WAN / VLAN10/20/30/40 / SYNC | 10.20.0.11 (WAN), 10.0.99.2 (SYNC) | pfSense CE 2.7.2, CARP advskew 100, pfsync/XMLRPC, Kea DHCP standby (sin OpenVPN/RADIUS), Suricata IDS 7.0.8 |
| 3 | CID-SRV1 | DNS primario / BD primaria | VLAN 20 Servidores | 10.0.20.5 | BIND9 primario, MySQL 9.7.4 (GTID + TLS, primario), Kea primary |
| 4 | CID-SRV2 | DNS secundario / BD réplica | VLAN 20 Servidores | 10.0.20.6 | BIND9 secundario, MySQL 9.7.4 (GTID + TLS, read_only, réplica), Kea standby |
| 5 | CID-NAS (TrueNAS) | Almacenamiento central | VLAN 20 Servidores | 10.0.20.7 | TrueNAS SCALE, ZFS (pool pool-cid, RAIDZ2), NFSv4.2 2049, SMB, snapshots |
| 6 | CID-WEB1 | Servidor web portal (MASTER) | VLAN 30 DMZ | 10.0.30.5 | Nginx (TLS), Keepalived VRRP id 30 prioridad 150, health_check /healthz |
| 7 | CID-WEB2 | Servidor web portal (BACKUP) | VLAN 30 DMZ | 10.0.30.6 | Nginx (TLS), Keepalived VRRP id 30 prioridad 100, health_check /healthz |
| 8 | CID-MGMT | Gestión y monitoreo | VLAN 40 Gestión | 10.0.40.5 | Nagios Core 4.4.6, rsyslog central (514), AIDE 0.19.3, auditd, Chrony, AdGuard Home/DNS |
| 9 | cli1 | Cliente de pruebas | VLAN 10 Usuarios | 10.0.10.20 (DHCP) | Estación de validación (DHCP, DNS, TLS, bloqueos Default-Deny) |

## VIPs / direcciones compartidas

| VIP | Uso |
|---|---|
| 10.20.0.12 | CARP WAN |
| 10.0.10.1 / 10.0.20.1 / 10.0.30.1 / 10.0.40.1 | Gateways CARP por VLAN |
| 10.0.30.10 | VIP portal web (Keepalived) |
| 10.0.50.0/24 | Pool túnel OpenVPN remoto (UDP 1194, solo FW1) |

## VLANs

| VLAN | Nombre | Subred |
|---|---|---|
| 10 | USUARIOS | 10.0.10.0/24 |
| 20 | SERVIDORES | 10.0.20.0/24 |
| 30 | DMZ | 10.0.30.0/24 |
| 40 | GESTIÓN/ADMIN | 10.0.40.0/24 |
