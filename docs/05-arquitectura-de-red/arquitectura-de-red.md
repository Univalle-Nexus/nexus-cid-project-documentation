# Arquitectura de Red, Direccionamiento IP y Matriz de Flujos — NEXUS
**Issue vinculado:** `HU-08` (Sub-tarea de `HU-01`) | **Milestone:** Sprint 1 - Planeación

## 1. Distribución Lógica y Sedes (Topología Hub-and-Spoke)
La red corporativa conecta tres ubicaciones lógicas (120 usuarios totales) bajo un esquema **Hub-and-Spoke**:
* **Sede Principal — Buenaventura (Hub):** Concentra los servicios críticos (Portal de Clientes, Facturación, Correo Corporativo), bases de datos, almacenamiento, monitoreo y administración. Opera con perímetro en alta disponibilidad (`BV-FW01` / `BV-FW02`).
* **Sucursal — Cali (Spoke 1):** Red local de usuarios gestionada por `CA-FW01`. Se conecta a Buenaventura mediante túnel VPN WireGuard site-to-site.
* **Sucursal — Guapi (Spoke 2):** Red local de usuarios gestionada por `GU-FW01`. Se conecta a Buenaventura mediante túnel VPN WireGuard site-to-site.
* **Aislamiento entre sucursales:** El tráfico directo entre Cali y Guapi está bloqueado por política de seguridad; toda comunicación autorizada pasa y es inspeccionada en el Hub de Buenaventura.

## 2. Segmentación por Zonas y Plan de Direccionamiento IP

### 2.1 Red de Transporte / Simulación WAN (Enlace entre Sedes)
| Dispositivo | Rol / Sede | Interfaz WAN | IP Asignada | Máscara | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BV-FW01` | Firewall Principal (Buenaventura) | `em0` (Bridged) | `192.168.50.10` | `255.255.255.0` | `192.168.50.1` |
| `BV-FW02` | Firewall Respaldo HA (Buenaventura) | `em0` (Bridged) | `192.168.50.11` | `255.255.255.0` | `192.168.50.1` |
| `CA-FW01` | Firewall Sucursal Cali | `em0` (Bridged) | `192.168.50.20` | `255.255.255.0` | `192.168.50.1` |
| `GU-FW01` | Firewall Sucursal Guapi | `em0` (Bridged) | `192.168.50.30` | `255.255.255.0` | `192.168.50.1` |

### 2.2 Túneles VPN Site-to-Site (WireGuard)
| Enlace | Subred de Tránsito | Extremo Buenaventura | Extremo Sucursal | Puerto UDP |
| :--- | :--- | :--- | :--- | :--- |
| **Buenaventura ↔ Cali** | `10.255.1.0/30` | `10.255.1.1` (`BV-FW01`) | `10.255.1.2` (`CA-FW01`) | `51820` |
| **Buenaventura ↔ Guapi** | `10.255.2.0/30` | `10.255.2.1` (`BV-FW01`) | `10.255.2.2` (`GU-FW01`) | `51821` |

### 2.3 Segmentación Interna por VLAN y Zonas de Seguridad
| Zona / Sede | VLAN / Red VirtualBox | Subred | Gateway / VIP | Rango Hosts / Servicios |
| :--- | :--- | :--- | :--- | :--- |
| **BV – Usuarios** | `VLAN 10` (`intnet-bv-usr`) | `10.10.10.0/24` | `10.10.10.1` | `10.10.10.100 – .150` (DHCP Clientes BV: `BV-CLI01`) |
| **BV – Servidores Internos** | `VLAN 20` (`intnet-bv-srv`) | `10.10.20.0/24` | `10.10.20.1` | `.20` BD PostgreSQL (`BV-SRV02`)<br>`.30` TrueNAS (`BV-NAS01`)<br>`.40` Monitoreo/Logs (`BV-MON01`)<br>`.50` Correo Corporativo (`BV-MAIL`) |
| **BV – Gestión (OOB)** | `VLAN 30` (`intnet-bv-mgt`) | `10.10.30.0/24` | `10.10.30.1` | `.10` Consola Admin / Salida túnel VPN + MFA |
| **BV – DMZ** | `VLAN 40` (`intnet-bv-dmz`) | `10.10.40.0/24` | `10.10.40.1` | `.100` VIP Portal/Facturación (`BV-SRV01`)<br>`.101` Nodo Web 1 / `.102` Nodo Web 2 |
| **Cali – Usuarios** | LAN Cali (`intnet-cali`) | `10.20.10.0/24` | `10.20.10.1` | `10.20.10.100 – .150` (DHCP Clientes Cali: `CA-CLI01`) |
| **Guapi – Usuarios** | LAN Guapi (`intnet-guapi`) | `10.30.10.0/24` | `10.30.10.1` | `10.30.10.100 – .150` (DHCP Clientes Guapi: `GU-CLI01`) |

## 3. Puntos de Control y Matriz de Flujos Permitidos (Política Default-Deny)
Todo tráfico no listado explícitamente en esta matriz es descartado y registrado por `BV-FW01`, `CA-FW01` y `GU-FW01`.

| ID Regla | Origen | Destino | Protocolo / Puerto | Acción | Justificación Técnica (CID) |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **FL-01** | `VLAN 10` (BV), `Cali`, `Guapi` | `VLAN 40` (`10.10.40.100` VIP Web) | `TCP 443` (HTTPS) | **PERMITIR** | Acceso cifrado de empleados al portal y facturación (**C/D**). |
| **FL-02** | `VLAN 10` (BV), `Cali`, `Guapi` | `VLAN 20` (`10.10.20.50` Correo) | `TCP 465, 993` (SMTPS/IMAPS) | **PERMITIR** | Envío y consulta cifrada de correo corporativo (**C/I**). |
| **FL-03** | `VLAN 10` (BV), `Cali`, `Guapi` | `BV-FW01` (`10.10.10.1`) | `UDP/TCP 53` (DNS) | **PERMITIR** | Resolución de nombres interna controlada (**D**). |
| **FL-04** | `VLAN 40` (`BV-SRV01` Web) | `VLAN 20` (`10.10.20.20` BD) | `TCP 5432` (PostgreSQL TLS) | **PERMITIR** | Únicamente la capa de aplicación consulta la base de datos (**C/I**). |
| **FL-05** | `VLAN 10` (BV), `Cali`, `Guapi` | `VLAN 20` (`10.10.20.20` BD) | `CUALQUIERA` | **DENEGAR + LOG** | Impide acceso directo de usuarios finales a la BD (**C/I**). |
| **FL-06** | `Cali` (`10.20.10.0/24`) | `Guapi` (`10.30.10.0/24`) | `CUALQUIERA` | **DENEGAR + LOG** | Bloquea tráfico lateral entre sucursales (**C**). |
| **FL-07** | `VLAN 30` (Gestión + VPN MFA) | Todas las VLANs y Firewalls | `TCP 22, 443, 8443` | **PERMITIR** | Administración fuera de banda exclusiva con MFA (**C**). |
| **FL-08** | Todas las VLANs / Firewalls | `VLAN 20` (`10.10.20.40` Monitoreo) | `UDP 514` (Syslog), `UDP 123` (NTP), `TCP 10050` | **PERMITIR** | Centralización de logs, sincronización horaria y monitoreo (**I/D**). |
| **FL-09** | `VLAN 20` (Servidores) | `VLAN 20` (`10.10.20.30` TrueNAS) | `TCP 445` (SMB3 cifrado) / `TCP 22` | **PERMITIR** | Envío cifrado de respaldos hacia almacenamiento RAIDZ (**I/D**). |
| **FL-10** | `CUALQUIERA` | `CUALQUIERA` | `CUALQUIERA` | **DENEGAR + LOG** | Regla implícita de denegación por defecto (*Default-Deny*). |