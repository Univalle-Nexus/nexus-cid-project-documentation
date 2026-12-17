# Arquitectura de Red y Topología — Proyecto NEXUS (CID)

Documentación técnica del diseño lógico, segmentación por VLANs, direccionamiento IP y matriz de flujos (*Default-Deny*) implementados en el laboratorio virtualizado del proyecto **NEXUS** bajo la tríada **Confidencialidad, Integridad y Disponibilidad (CID)**.

---

## 1. Alcance: Escenario Multisede vs. Laboratorio Desplegado

| Sede | Usuarios | Estado | Alcance |
| :--- | :---: | :--- | :--- |
| **Buenaventura (Principal)** | 65 | **Desplegada y auditada** | Laboratorio completo en VirtualBox 7.2.22 (8 VMs base + 1 cliente de pruebas). |
| **Cali (Sucursal)** | 35 | Diseño lógico | Proyectada para expansión futura (túneles Site-to-Site IPsec/WireGuard). |
| **Guapi (Sucursal)** | 20 | Diseño lógico | Proyectada para expansión futura (túneles Site-to-Site IPsec/WireGuard). |

---

## 2. Diagramas de la Arquitectura

### 2.1. Arquitectura General de la Infraestructura
![Arquitectura general de la infraestructura](01_arquitectura_general.png)

> **Nota técnica de conciliación:** En el diagrama conceptual original se rotulan srv1 y srv2 con PostgreSQL; en el **laboratorio efectivamente desplegado y auditado** el motor de base de datos es **MySQL 9.7.4** con replicación GTID/TLS en el puerto TCP 3306 (como reflejan las reglas de bloqueo MySQL 3306 en el mismo esquema).

### 2.2. Matriz de Flujos del Firewall (*Default-Deny*)
![Matriz de flujos del firewall](02_matriz_flujos_firewall.png)

---

## 3. Tabla de Direccionamiento IP, VLANs y Redes VirtualBox

| Zona / VLAN | Subred (CIDR) | Gateway (VIP CARP) | Red Interna VirtualBox (intnet) | Propósito / Notas |
| :--- | :--- | :--- | :--- | :--- |
| **WAN Laboratorio** | 10.20.0.0/24 | 10.20.0.12 (VIP) | cid-wan | Salida perimetral (CID-FW1 .10, CID-FW2 .11). |
| **VLAN 10 — Usuarios** | 10.0.10.0/24 | 10.0.10.1 | cid-vlan10-users | Estaciones de trabajo y cliente de pruebas (.20). |
| **VLAN 20 — Servidores** | 10.0.20.0/24 | 10.0.20.1 | cid-vlan20-servers | DNS BIND 9.20.24, MySQL 9.7.4 GTID/TLS y TrueNAS SCALE. |
| **VLAN 30 — DMZ** | 10.0.30.0/24 | 10.0.30.1 | cid-vlan30-dmz | Portal web Nginx + Keepalived (VIP 10.0.30.10). |
| **VLAN 40 — Gestión** | 10.0.40.0/24 | 10.0.40.1 | cid-vlan40-mgmt | Red administrativa aislada (CID-MGMT, 10.0.40.5). |
| **SYNC (Alta Disponibilidad)** | 10.0.99.0/24 | N/A | cid-sync | Enlace dedicado para pfsync, XMLRPC y Kea DHCP HA. |
| **Túnel OpenVPN** | 10.0.50.0/24 | N/A | UDP 1194 | Acceso remoto administrativo con FreeRADIUS + TOTP. |

---

## 4. Inventario de Máquinas Virtuales (8 VMs Base + 1 Cliente)

| Hostname | Rol | Zona / VLAN | IP | Tecnologías Principales |
| :--- | :--- | :--- | :--- | :--- |
| **CID-FW1** | Firewall **MASTER** | WAN / Todas / SYNC | 10.20.0.10 | pfSense CE 2.7.2, CARP (dvskew 0), Kea DHCP Pri, OpenVPN, FreeRADIUS, Suricata. |
| **CID-FW2** | Firewall **BACKUP** | WAN / Todas / SYNC | 10.20.0.11 | pfSense CE 2.7.2, CARP (dvskew 100), pfsync, Kea DHCP Standby, Suricata. |
| **CID-SRV1** | Datos **PRIMARIO** | VLAN 20 | 10.0.20.5 | BIND 9.20.24, MySQL 9.7.4 (GTID + TLS obligatorio). |
| **CID-SRV2** | Datos **RÉPLICA** | VLAN 20 | 10.0.20.6 | BIND 9.20.24, MySQL 9.7.4 (
ead_only, GTID + TLS). |
| **TrueNAS** | Almacenamiento | VLAN 20 | 10.0.20.7 | TrueNAS SCALE, ZFS RAIDZ2, NFSv4.2, snapshots y respaldos ge + SHA-256. |
| **CID-WEB1** | Web DMZ **MASTER** | VLAN 30 | 10.0.30.5 | Nginx (TLS 1.2/1.3), Keepalived (VRRP id 30, prioridad 150). |
| **CID-WEB2** | Web DMZ **BACKUP** | VLAN 30 | 10.0.30.6 | Nginx (TLS 1.2/1.3), Keepalived (VRRP id 30, prioridad 100). |
| **CID-MGMT** | Gestión y Monitoreo | VLAN 40 | 10.0.40.5 | Nagios Core 4.4.6, 
syslog, AIDE 0.19.3, uditd, Chrony, AdGuard Home. |
| **cli1** | Cliente de Pruebas | VLAN 10 | 10.0.10.20 | Validación DHCP, DNS, TLS y bloqueos *Default-Deny*. |

---

## 5. Resumen de Reglas del Firewall (*Default-Deny*)

| Origen | Destino | Puerto / Protocolo | Acción | Justificación |
| :--- | :--- | :--- | :---: | :--- |
| **VLAN 10** | VLAN 30 (10.0.30.10) / DNS | TCP 443, UDP-TCP 53 | **PERMITIR** | Acceso al portal HTTPS y resolución DNS. |
| **VLAN 10** | VLAN 20 (MySQL) | TCP 3306 | **DENEGAR** | Evitar movimiento lateral hacia la base de datos. |
| **VLAN 10** | VLAN 40 (Gestión) | Todo | **DENEGAR** | Aislamiento total de la red de administración. |
| **VLAN 30** | VLAN 20 (TrueNAS) | TCP-UDP 2049 | **PERMITIR** | Montaje NFSv4.2 compartido para WEB1/WEB2. |
| **OpenVPN** | VLAN 40 (10.0.40.5) | TCP 2222, 80, 443 | **PERMITIR** | Administración segura tras validar MFA (TOTP). |
| **Cualquiera** | Cualquiera no listado | Todo | **DENEGAR** | Política implícita **Default-Deny**. |
