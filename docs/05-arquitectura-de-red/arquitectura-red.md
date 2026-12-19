# Arquitectura de Red, Direccionamiento IP y Matriz de Flujos — NEXUS (CID)

## 1. Alcance y modelo

Laboratorio CID desplegado y auditado en un único hipervisor (VirtualBox) simulando la red WAN en `10.20.0.0/24`. Perímetro redundante con par pfSense (`CID-FW1`/`CID-FW2`) actuando como gateway redundante (VIP `.1` en cada VLAN). VPN remota configurada exclusivamente en `CID-FW1` (MASTER) con autenticación MFA basada en FreeRADIUS TOTP.

## 2. Plan de direccionamiento IP (Tabla 1)

| Subred | Gateway / VIP | Host | IP | Rol / servicios principales |
|---|---|---|---|---|
| WAN laboratorio `10.20.0.0/24` | VIP `10.20.0.12` | `CID-FW1` | `10.20.0.10` | pfSense HA (MASTER/BACKUP) |
| WAN laboratorio `10.20.0.0/24` | VIP `10.20.0.12` | `CID-FW2` | `10.20.0.11` | pfSense HA (MASTER/BACKUP) |
| VLAN 10 Usuarios `10.0.10.0/24` | `10.0.10.1` | `cli1` | `10.0.10.20` (DHCP pool) | Cliente de pruebas / estación admin; 120 usuarios (DHCP) |
| VLAN 20 Servidores `10.0.20.0/24` | `10.0.20.1` | `CID-SRV1` | `10.0.20.5` | MySQL 9.7.4 primario, Kea primary, BIND9 |
| VLAN 20 Servidores `10.0.20.0/24` | `10.0.20.1` | `CID-SRV2` | `10.0.20.6` | MySQL 9.7.4 réplica, Kea standby, BIND9 secundario |
| VLAN 20 Servidores `10.0.20.0/24` | `10.0.20.1` | `CID-NAS` (TrueNAS) | `10.0.20.7` | TrueNAS SCALE, NFS 2049, ZFS |
| VLAN 30 DMZ `10.0.30.0/24` | `10.0.30.1` | `CID-WEB1` | `10.0.30.5` | Nginx, keepalived, portal |
| VLAN 30 DMZ `10.0.30.0/24` | `10.0.30.1` | `CID-WEB2` | `10.0.30.6` | Nginx, keepalived, portal |
| VLAN 30 DMZ `10.0.30.0/24` | VIP portal `10.0.30.10` | `keepalived` | `10.0.30.10` | VIP balanceo portal |
| VLAN 40 Gestión `10.0.40.0/24` | `10.0.40.1` | `CID-MGMT` | `10.0.40.5` | DNS, Nagios, rsyslog, AIDE/FIM |
| VPN remota `10.0.50.0/24` | — | Pool OpenVPN | `10.0.50.x` | Túnel OpenVPN UDP 1194 (solo FW1) |
| SYNC HA `10.0.99.0/24` | — | `CID-FW1` / `CID-FW2` | `10.0.99.1` / `10.0.99.2` | pfsync + XMLRPC |

## 3. Segmentación por zonas/VLAN (VirtualBox)

| Zona / VLAN | Subred | Gateway (VIP CARP) | Red VirtualBox (intnet) | Propósito |
|---|---|---|---|---|
| WAN laboratorio | `10.20.0.0/24` | `10.20.0.12` (VIP) | `cid-wan` | Salida perimetral (FW1 .10, FW2 .11). |
| VLAN 10 — Usuarios | `10.0.10.0/24` | `10.0.10.1` | `cid-vlan10-users` | Estaciones de trabajo / cliente de pruebas (.20). |
| VLAN 20 — Servidores | `10.0.20.0/24` | `10.0.20.1` | `cid-vlan20-servers` | DNS BIND 9, MySQL 9.7.4 GTID/TLS, TrueNAS SCALE. |
| VLAN 30 — DMZ | `10.0.30.0/24` | `10.0.30.1` | `cid-vlan30-dmz` | Portal web Nginx + Keepalived (VIP 10.0.30.10). |
| VLAN 40 — Gestión | `10.0.40.0/24` | `10.0.40.1` | `cid-vlan40-mgmt` | Red administrativa aislada (CID-MGMT). |
| SYNC (HA) | `10.0.99.0/24` | N/A | `cid-sync` | pfsync, XMLRPC y Kea DHCP HA. |
| Túnel OpenVPN | `10.0.50.0/24` | N/A | UDP 1194 | Acceso remoto admin con FreeRADIUS + TOTP. |

## 4. Matriz de flujos del firewall (Tabla 2, Default-Deny)

Todo tráfico no listado explícitamente se descarta (regla implícita de denegación por defecto).

| Origen | Destino | Puerto/Prot. | Acción | Justificación | Pilar CID |
|---|---|---|---|---|---|
| Cualquiera (WAN) | VIP portal (`10.0.30.10`) | 80, 443 TCP | PERMITIR | Acceso web público a DMZ | D |
| VPN Remota | `CID-FW1` (`10.20.0.10`) | 1194 UDP | PERMITIR | Túnel VPN Remota (MFA TOTP) | C |
| VLAN 10 | VLAN 30 portal / DNS | 443 TCP, 53 TCP/UDP | PERMITIR | VLAN 10 -> VLAN 30 portal / DNS | D |
| VLAN 10 | VLAN 20 (MySQL) | 3306 TCP | DENEGAR | VLAN 10 -> VLAN 20 MySQL 3306 (USER RULE) | C/I |
| VLAN 10 | VLAN 40 Gestión | Todo | DENEGAR | VLAN 10 -> VLAN 40 gestión | C |
| VLAN 20 | VLAN 30 | Todo (salvo 53) | DENEGAR | VLAN 20 -> VLAN 30 (salvo DNS) | C |
| VLAN 20 | VLAN 40 | 53 UDP/TCP | RESTRINGIDO | VLAN 20 -> VLAN 40 (solo DNS) | C/D |
| VLAN 30 | VLAN 20 (NFS) | 2049 TCP/UDP | PERMITIR | VLAN 30 -> VLAN 20 NFS 2049 | D/I |
| VLAN 30 | VLAN 20 (MySQL) | 3306 TCP | DENEGAR | VLAN 30 -> VLAN 20 MySQL 3306 | C/I |
| VLAN 30 | VLAN 40 | 53 UDP/TCP | RESTRINGIDO | VLAN 30 -> VLAN 40 (solo DNS) | C |
| VLAN 40 | VLAN 20 / VLAN 30 | 22 SSH, 80, 443 | PERMITIR | Administración VLAN 40 -> VLAN 20/30 | C |
| VLAN 40 | VLAN 10 | Todo (salvo ICMP) | DENEGAR | VLAN 40 -> VLAN 10 (salvo ICMP) | C |
| Cualquiera | Cualquiera | Todo | DENEGAR | Política restrictiva por defecto (Default Deny) | C/I/D |

## 5. Suposiciones / notas de diseño

1. El tráfico inter-VLAN es inspeccionado por el par pfSense que actúa como gateway redundante (VIP `.1` en cada VLAN).
2. El entorno está consolidado en un único hipervisor (VirtualBox) simulando la red WAN en el segmento `10.20.0.0/24`.
3. La VPN remota está configurada exclusivamente en `CID-FW1` (Master) con autenticación MFA basada en FreeRADIUS TOTP.
