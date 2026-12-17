# Inventario de Activos Críticos — NEXUS

- **Issue vinculado:** `HU-07`
- **Milestone:** `Sprint 1 - Planeación`
- **Esquema de direccionamiento vigente:** `10.0.X.0/24` (infraestructura de laboratorio desplegada en VirtualBox 7.2.22 para la sede principal **Buenaventura**).

---

## 1. Tabla Maestra de Activos (11 Activos)

| ID Activo | Nombre / Host | Tipo / Tecnología | Ubicación Lógica / Red / IP | Pilar Crítico | Propietario |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **ACT-01** | `CID-FW1` / `CID-FW2` (`pfSense CE 2.7.2`) | Cortafuegos perimetral en alta disponibilidad mediante **CARP**, `pfsync` y `XMLRPC`. | **Buenaventura** — WAN: `CID-FW1` (`10.20.0.10`), `CID-FW2` (`10.20.0.11`) y VIP (`10.20.0.12`). Enlace SYNC: `10.0.99.0/24` (`.1` / `.2`). Gateways virtuales de las VLAN: `10.0.10.1`, `10.0.20.1`, `10.0.30.1` y `10.0.40.1`. | **C / I / D** | Ricardo Cuero |
| **ACT-02** | Diseño lógico sedes remotas (**Cali** y **Guapi**) | Cortafuegos perimetrales proyectados para expansión futura multisede. | **Cali LAN (diseño):** 35 usuarios. **Guapi LAN (diseño):** 20 usuarios. No desplegados en el laboratorio actual. | **C / D** | Ricardo Cuero |
| **ACT-03** | Acceso remoto seguro **OpenVPN + FreeRADIUS + TOTP** | Infraestructura de acceso remoto administrativo cifrado (`AES-256-GCM`, `tls-crypt`) y autenticación multifactor. | Túnel **OpenVPN** (UDP `1194`) sobre `CID-FW1`. Pool asignado: `10.0.50.0/24` con acceso exclusivo hacia VLAN 40 (`10.0.40.0/24`). | **C / I** | Ricardo Cuero |
| **ACT-04** | `CID-WEB1` / `CID-WEB2` (`Nginx + Keepalived`) | Servidores web en alta disponibilidad (VRRP id 30) para el portal corporativo con HTTPS (TLS 1.2/1.3). | **Buenaventura** — DMZ, VLAN 30. `CID-WEB1`: `10.0.30.5` (MASTER); `CID-WEB2`: `10.0.30.6` (BACKUP); dirección virtual (**VIP**): `10.0.30.10`. | **C / D** | José Luis Mosquera |
| **ACT-05** | `CID-SRV1` / `CID-SRV2` (**MySQL 9.7.4** GTID + TLS) | Base de datos crítica con replicación GTID cifrada (`require_secure_transport = ON`) y verificación `CHECKSUM TABLE`. | **Buenaventura** — VLAN 20. Primario (`CID-SRV1`): `10.0.20.5`; Réplica (`CID-SRV2`): `10.0.20.6` (`read_only` / `super_read_only`). | **C / I / D** | José Luis Mosquera |
| **ACT-06** | Notificaciones SMTP TLS (**Postfix** en `CID-MGMT`) | Servicio de envío de alertas operativas y de monitoreo mediante Postfix hacia Gmail SMTP TLS. | **Buenaventura** — VLAN 40: `10.0.40.5`. | **C / I** | Marilin Montes |
| **ACT-07** | **TrueNAS SCALE** (`ZFS RAIDZ2` + NFSv4.2 + `age`) | Infraestructura de almacenamiento compartido, snapshots de solo lectura y respaldos cifrados (`age` + `SHA-256`). | **Buenaventura** — VLAN 20: `10.0.20.7`. | **I / D** | José Luis Mosquera |
| **ACT-08** | **`CID-MGMT`** (**Nagios Core 4.4.6**, `AIDE`, `auditd`, `rsyslog`, `Chrony`) | Plataforma centralizada de monitoreo (8 hosts / 39 servicios), integridad de archivos (588 entradas), logs y NTP. | **Buenaventura** — VLAN 40: `10.0.40.5`. | **I / D** | Marilin Montes |
| **ACT-09** | Repositorio Git y archivos de configuración críticos | Activo de documentación, control de versiones (sin secretos) y respaldos de configuración. | Repositorio GitHub `Univalle-Nexus` y archivos supervisados por `AIDE` en producción. | **I** | Marilin Montes |
| **ACT-10** | **BIND 9.20.24**, **AdGuard Home** y **Kea DHCP HA** | Servicios centrales de red para resolución interna de nombres (TSIG) y asignación dinámica de IPs redundante. | **DNS BIND:** `CID-SRV1` (`10.0.20.5`) y `CID-SRV2` (`10.0.20.6`). **AdGuard Home:** `CID-MGMT` (`10.0.40.5`). **Kea DHCP HA:** `CID-FW1`/`CID-FW2`. | **D** | Ricardo Cuero |
| **ACT-11** | Estación cliente de laboratorio (`cli1`) | Estación de prueba en red de usuarios para validación de DHCP, conectividad, TLS y bloqueos *Default-Deny*. | **Buenaventura** — VLAN 10 (`10.0.10.20`, dentro del pool DHCP `.20–.254`). | **C / D** | José Luis Mosquera |

---

## 2. Resumen de Segmentación y Gateways por Zona

| Zona / VLAN | Nombre | Subred vigente | Gateway / VIP | Red VirtualBox (`intnet`) | Rol en la arquitectura |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Usuarios | `10.0.10.0/24` | `10.0.10.1` | `cid-vlan10-users` | Estaciones de trabajo de la sede principal Buenaventura. |
| **VLAN 20** | Servidores | `10.0.20.0/24` | `10.0.20.1` | `cid-vlan20-servers` | Aloja MySQL 9.7.4 (`SRV1`/`SRV2`), BIND 9.20.24 y TrueNAS SCALE. |
| **VLAN 30** | DMZ | `10.0.30.0/24` | `10.0.30.1` | `cid-vlan30-dmz` | Zona desmilitarizada para `CID-WEB1`/`WEB2` (VIP `10.0.30.10`). |
| **VLAN 40** | Gestión | `10.0.40.0/24` | `10.0.40.1` | `cid-vlan40-mgmt` | Red restringida para `CID-MGMT` (`10.0.40.5`), Nagios, rsyslog y administración SSH. |
| **SYNC** | Sincronización HA | `10.0.99.0/24` | No aplica | `cid-sync` | Enlace dedicado para `pfsync` y `XMLRPC` entre `CID-FW1` y `CID-FW2`. |
| **VPN** | Acceso Remoto | `10.0.50.0/24` | N/A | Túnel UDP `1194` | Pool OpenVPN con autenticación FreeRADIUS + TOTP. |

---

## 3. Función de los Componentes Principales

- **CARP:** Administra las direcciones IP virtuales y permite la conmutación del firewall activo hacia el equipo de respaldo.
- **`pfsync`:** Sincroniza la tabla de estados de conexión entre `CID-FW1` y `CID-FW2` para favorecer la continuidad de las sesiones.
- **`XMLRPC`:** Sincroniza configuraciones entre los equipos pfSense del esquema de alta disponibilidad.
- **OpenVPN + FreeRADIUS + TOTP:** Proporcionan acceso remoto administrativo cifrado con triple factor (certificado, contraseña y OTP).
- **Keepalived (VRRP id 30):** Administra la VIP `10.0.30.10` del portal web para la conmutación automático entre `CID-WEB1` y `CID-WEB2`.
- **MySQL 9.7.4 (GTID + TLS):** Gestiona la base de datos con replicación cifrada y verificación de consistencia mediante `CHECKSUM TABLE`.
- **TrueNAS SCALE (RAIDZ2 + `age`):** Ofrece almacenamiento tolerante a fallos con ZFS, NFSv4.2 para la DMZ y respaldos cifrados con `age` y `SHA-256`.
- **Nagios Core 4.4.6:** Supervisa la disponibilidad de 8 hosts y 39 servicios con alertas SMTP TLS.
- **`AIDE` 0.19.3 + `auditd`:** `AIDE` detecta cambios en 588 archivos críticos mediante `SHA-256`; `auditd` identifica qué UID y proceso los ejecutó.
- **`rsyslog` y `Chrony` (NTP):** `rsyslog` centraliza los logs en `10.0.40.5:514`; `Chrony` sincroniza los relojes para correlación forense.
- **BIND 9.20.24 + AdGuard Home:** Proveen resolución DNS interna redundante (transferencia restringida por TSIG) y filtrado DNS.
- **Git:** Conserva el historial de versiones de documentación y configuraciones sanitizadas.

---

## 4. Consideraciones del Inventario

1. El direccionamiento `10.0.X.0/24` corresponde al esquema efectivamente desplegado en el laboratorio virtualizado de la sede principal Buenaventura.
2. Las direcciones virtuales CARP (`10.0.10.1`, `10.0.20.1`, `10.0.30.1`, `10.0.40.1` y `10.20.0.12`) son compartidas por el clúster pfSense.
3. La VLAN 40 se reserva exclusivamente para gestión; el acceso desde VLAN 10 está bloqueado por política *Default-Deny*.
4. La replicación MySQL GTID complementa, pero no sustituye, los respaldos cifrados en TrueNAS ni las pruebas de restauración.
5. Los mecanismos RAIDZ2, snapshots y la estrategia 3-2-1-1-0 cumplen funciones complementarias dentro de la protección de la información.

---

## 5. Resultado Esperado

Este inventario establece la referencia oficial y real de los activos tecnológicos desplegados en el proyecto **NEXUS**, sirviendo como base directa para la **Matriz de Amenazas y Vulnerabilidades (`HU-16`)**, el **Registro de Riesgos (`HU-17`)** y la auditoría técnica final.
