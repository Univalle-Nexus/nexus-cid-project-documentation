# pfSense CE 2.7.2 — Perímetro en Alta Disponibilidad

Clúster activo-pasivo de firewalls perimetrales (CID-FW1: 10.20.0.10 MASTER y CID-FW2: 10.20.0.11 BACKUP).

## Configuración Principal
* **Alta Disponibilidad:** **CARP** para VIPs de WAN y VLANs (10, 20, 30, 40), **pfsync** para estados y **XMLRPC** sobre el enlace SYNC (10.0.99.0/24).
* **Servicios:** **Kea DHCP HA**, **Suricata IDS** y **OpenVPN** (UDP 1194, pool 10.0.50.0/24) con **FreeRADIUS + TOTP** exclusivo en CID-FW1.
* **Política:** Segmentación por 4 VLANs 802.1Q con reglas **Default-Deny**.



## Diagrama: 01 arquitectura pfsense
![01 arquitectura pfsense](01_arquitectura_pfsense.png)

