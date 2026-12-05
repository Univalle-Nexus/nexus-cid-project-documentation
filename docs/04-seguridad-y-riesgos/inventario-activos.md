# Inventario de Activos Críticos — NEXUS
**Issue vinculado:** `HU-07` | **Milestone:** Sprint 1 - Planeación  
**Esquema de direccionamiento vigente:** `10.0.X.0/24` (conciliado respecto al diseño conceptual `172.16.x.x` / `10.10.x.x`)

## 1. Tabla Maestra de Activos (11 Activos)
| ID Activo | Nombre / Host | Tipo / Tecnología | Ubicación Lógica / Red / IP | Pilar Crítico | Propietario |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **ACT-01** | `BV-FW01` / `BV-FW02` (pfSense 2.7.2) | Cortafuegos Perimetral HA (CARP / pfsync / XMLRPC) | Buenaventura — WAN (`10.20.0.10`/`.11`, VIP `.12`), SYNC (`10.0.99.0/24`) y Gateways VIP VLANs (`10.0.10.1`, `10.0.20.1`, `10.0.30.1`, `10.0.40.1`) | C / I / D | Integrante 1 (PO) |
| **ACT-02** | `CA-FW01` y `GU-FW01` (pfSense 2.7.2) | Cortafuegos Sucursales (Spokes) | Cali LAN (`10.20.10.1/24`) y Guapi LAN (`10.30.10.1/24`) | C / D | Integrante 1 (PO) |
| **ACT-03** | Túneles VPN WireGuard + Acceso MFA | Canal de Comunicación Cifrado | Inter-sede (`10.255.1.0/30` BV–Cali y `10.255.2.0/30` BV–Guapi) + Acceso Remoto Admin | C / I | Integrante 1 (PO) |
| **ACT-04** | `BV-SRV01` (`WEB1` / `WEB2` Nginx + Keepalived) | Servidor Web HA (Portal y Facturación) | Buenaventura DMZ — `VLAN 30` (`10.0.30.10` / `.11`, VIP `10.0.30.100`) | C / D | Integrante 3 (QA) |
| **ACT-05** | `BV-SRV02` (PostgreSQL Primario / Réplica) | Base de Datos Crítica (Facturación) | Buenaventura Servidores — `VLAN 20` (`10.0.20.20` / `.21`) | C / I / D | Integrante 3 (QA) |
| **ACT-06** | `BV-MAIL` (Postfix / Dovecot + SPF/DKIM/DMARC) | Servidor de Correo Corporativo | Buenaventura Servidores — `VLAN 20` (`10.0.20.50`) | C / I | Integrante 2 (SM) |
| **ACT-07** | `BV-NAS01` (TrueNAS RAIDZ2) | Almacenamiento y Respaldo 3-2-1 | Buenaventura Servidores — `VLAN 20` (`10.0.20.30`) | I / D | Integrante 3 (QA) |
| **ACT-08** | `BV-MON01` (Zabbix + Wazuh FIM + Syslog + NTP) | Monitoreo, Integridad y Auditoría | Buenaventura Servidores — `VLAN 20` (`10.0.20.40`) | I / D | Integrante 2 (SM) |
| **ACT-09** | Repositorio Git y Archivos `config.xml` | Activo de Configuración y Código | GitHub (`Univalle-Nexus`) + Estación Admin en `VLAN 40` Gestión (`10.0.40.0/24`) | I | Integrante 2 (SM) |
| **ACT-10** | `BV-SRV03` (DHCP Kea + DNS Interno) | Servicios Core de Red | Buenaventura Servidores — `VLAN 20` (`10.0.20.10` / DHCP en `BV-FW01`) | D | Integrante 1 (PO) |
| **ACT-11** | Estaciones Cliente (`BV-CLI01`, `CA-CLI01`, `GU-CLI01`) | Puntos Finales de Usuario (120 usuarios simulados) | Buenaventura `VLAN 10` (`10.0.10.0/24`), Cali (`10.20.10.0/24`) y Guapi (`10.30.10.0/24`) | C / D | Integrante 3 (QA) |

## 2. Resumen de Segmentación y Gateways por Zona
| Zona / VLAN | Nombre | Subred Vigente | Gateway / VIP | Rol en la Arquitectura |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Usuarios | `10.0.10.0/24` | `10.0.10.1` | Estaciones de trabajo de la sede principal Buenaventura. |
| **VLAN 20** | Servidores | `10.0.20.0/24` | `10.0.20.1` | Base de datos, correo, almacenamiento TrueNAS, monitoreo y servicios core. |
| **VLAN 30** | DMZ | `10.0.30.0/24` | `10.0.30.1` | Zona desmilitarizada para Portal de Clientes y Facturación (`Nginx + Keepalived`). |
| **VLAN 40** | Gestión | `10.0.40.0/24` | `10.0.40.1` | Administración restringida (SSH/WebGUI de firewalls y servidores) con mínimo privilegio. |
| **SYNC** | Sincronización HA | `10.0.99.0/24` | — | Enlace dedicado `pfsync` y `XMLRPC` entre `BV-FW01` (`.1`) y `BV-FW02` (`.2`). |
