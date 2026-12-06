# Inventario de Activos Críticos — NEXUS

* **Issue vinculado:** `HU-07`
* **Milestone:** `Sprint 1 - Planeación`
* **Esquema de direccionamiento vigente:** `10.0.X.0/24` (conciliado respecto al diseño conceptual `172.16.x.x` / `10.10.x.x`).

---

## 1. Tabla Maestra de Activos (11 Activos)

| ID Activo | Nombre / Host | Tipo / Tecnología | Ubicación Lógica / Red / IP | Pilar Crítico | Propietario |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **ACT-01** | `BV-FW01` / `BV-FW02` (`pfSense 2.7.2`) | Cortafuegos perimetral en alta disponibilidad mediante CARP, `pfsync` y `XMLRPC`. | **Buenaventura** — WAN: `BV-FW01` (`10.20.0.10`), `BV-FW02` (`10.20.0.11`) y VIP (`10.20.0.12`). Enlace SYNC: `10.0.99.0/24`, con `BV-FW01` (`10.0.99.1`) y `BV-FW02` (`10.0.99.2`). Gateways virtuales de las VLAN: `10.0.10.1`, `10.0.20.1`, `10.0.30.1` y `10.0.40.1`. | **C / I / D** | Integrante 1 (PO) |
| **ACT-02** | `CA-FW01` y `GU-FW01` (`pfSense 2.7.2`) | Cortafuegos perimetrales de las sedes remotas (Cali y Guapi). | **Cali LAN:** `10.20.10.1/24`. **Guapi LAN:** `10.30.10.1/24`. Conectividad intersede mediante túneles VPN hacia Buenaventura. | **C / D** | Integrante 1 (PO) |
| **ACT-03** | Túneles VPN WireGuard y acceso remoto administrativo con MFA | Infraestructura de comunicación cifrada entre sedes y acceso remoto seguro. | Túnel Buenaventura-Cali: `10.255.1.0/30`. Túnel Buenaventura-Guapi: `10.255.2.0/30`. Acceso remoto administrativo mediante VPN y autenticación multifactor. | **C / I** | Integrante 1 (PO) |
| **ACT-04** | `BV-SRV01` (`WEB1` / `WEB2`) — `Nginx + Keepalived` | Servidores web en alta disponibilidad para el portal de clientes y facturación. | **Buenaventura** — DMZ, VLAN 30. `WEB1`: `10.0.30.10`; `WEB2`: `10.0.30.11`; dirección virtual (VIP): `10.0.30.100`. | **C / D** | Integrante 3 (QA) |
| **ACT-05** | `BV-SRV02` — PostgreSQL primario y réplica | Base de datos crítica para la gestión de facturación. | **Buenaventura** — VLAN 20. Servidor primario: `10.0.20.20`; servidor réplica: `10.0.20.21`. | **C / I / D** | Integrante 3 (QA) |
| **ACT-06** | `BV-MAIL` — `Postfix / Dovecot` + SPF, DKIM y DMARC | Servidor de correo corporativo con mecanismos de autenticación del dominio y protección del transporte. | **Buenaventura** — VLAN 20: `10.0.20.50`. | **C / I** | Integrante 2 (SM) |
| **ACT-07** | `BV-NAS01` — TrueNAS con RAIDZ2 | Infraestructura de almacenamiento y respaldo, integrada a la estrategia 3-2-1. | **Buenaventura** — VLAN 20: `10.0.20.30`. | **I / D** | Integrante 3 (QA) |
| **ACT-08** | `BV-MON01` — Zabbix, Wazuh FIM, Syslog y NTP | Plataforma centralizada de monitoreo, supervisión de integridad, registro de eventos y sincronización horaria. | **Buenaventura** — VLAN 20: `10.0.20.40`. | **I / D** | Integrante 2 (SM) |
| **ACT-09** | Repositorio Git y archivos de configuración `config.xml` | Activo de configuración, código fuente y control de versiones. | Repositorio GitHub `Univalle-Nexus` y estación administrativa ubicada en VLAN 40 (`10.0.40.0/24`). Los archivos `config.xml` corresponden a las configuraciones de los firewalls. | **I** | Integrante 2 (SM) |
| **ACT-10** | `BV-SRV03` — DNS interno. Servicio DHCP Kea en `BV-FW01` | Servicios centrales de red para resolución de nombres y asignación dinámica de direcciones IP. | **Buenaventura** — VLAN 20. DNS interno: `BV-SRV03` (`10.0.20.10`). DHCP Kea: servicio alojado en `BV-FW01`, con alcance sobre las VLAN configuradas. | **D** | Integrante 1 (PO) |
| **ACT-11** | Estaciones cliente (`BV-CLI01`, `CA-CLI01`, `GU-CLI01`) | Puntos finales de usuario, correspondientes a una población de 120 usuarios simulados. | **Buenaventura** — VLAN 10 (`10.0.10.0/24`). **Cali** — LAN (`10.20.10.0/24`). **Guapi** — LAN (`10.30.10.0/24`). | **C / D** | Integrante 3 (QA) |

---

## 2. Resumen de Segmentación y Gateways por Zona

| Zona / VLAN | Nombre | Subred vigente | Gateway / VIP | Rol en la arquitectura |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Usuarios | `10.0.10.0/24` | `10.0.10.1` | Estaciones de trabajo de los usuarios de la sede principal Buenaventura. |
| **VLAN 20** | Servidores | `10.0.20.0/24` | `10.0.20.1` | Aloja la base de datos, correo, almacenamiento, monitoreo, DNS y demás servicios internos. |
| **VLAN 30** | DMZ | `10.0.30.0/24` | `10.0.30.1` | Zona desmilitarizada para los servidores web del portal de clientes y facturación, con Nginx y Keepalived. |
| **VLAN 40** | Gestión | `10.0.40.0/24` | `10.0.40.1` | Red restringida para la administración de firewalls y servidores mediante SSH, WebGUI y controles de mínimo privilegio. |
| **SYNC** | Sincronización HA | `10.0.99.0/24` | No aplica | Enlace dedicado para la sincronización de estados mediante `pfsync` y de configuraciones mediante `XMLRPC` entre `BV-FW01` (`10.0.99.1`) y `BV-FW02` (`10.0.99.2`). |

---

## 3. Función de los Componentes Principales

Para mantener claridad en la arquitectura, se establecen las siguientes responsabilidades:

* **CARP:** Administra las direcciones IP virtuales y permite la conmutación del firewall activo hacia el equipo de respaldo.
* **pfsync:** Sincroniza la tabla de estados de conexión entre los firewalls para favorecer la continuidad de las sesiones.
* **XMLRPC:** Permite sincronizar configuraciones entre los equipos pfSense del esquema de alta disponibilidad.
* **WireGuard:** Proporciona túneles cifrados para la comunicación entre sedes y el acceso remoto definido en la arquitectura.
* **Keepalived:** Administra la dirección IP virtual del servicio web y permite que el nodo de respaldo asuma la atención cuando falla el nodo activo.
* **PostgreSQL:** Administra los registros de facturación mediante un nodo principal y una réplica.
* **TrueNAS RAIDZ2:** Proporciona almacenamiento con tolerancia a fallos de discos y capacidades de protección de integridad mediante ZFS.
* **Zabbix:** Supervisa la disponibilidad y el rendimiento de los servicios y recursos de infraestructura.
* **Wazuh FIM:** Detecta modificaciones en archivos y directorios críticos supervisados.
* **Syslog:** Centraliza los registros de eventos de los dispositivos y servidores configurados.
* **NTP:** Mantiene sincronizados los relojes de los equipos para facilitar la correlación de eventos.
* **Git:** Conserva el historial de versiones y cambios de los archivos de configuración y código administrados en el repositorio.

---

## 4. Consideraciones del Inventario

1. El direccionamiento `10.0.X.0/24` corresponde al esquema vigente de la infraestructura. Las redes de Cali y Guapi mantienen sus respectivos segmentos `10.20.10.0/24` y `10.30.10.0/24`.
2. Las direcciones virtuales de CARP corresponden a los gateways compartidos por los firewalls de Buenaventura. Las direcciones físicas de cada equipo se mantienen diferenciadas.
3. La VLAN 40 se reserva para tareas administrativas. El acceso desde las redes de usuarios debe estar restringido mediante reglas de firewall y mecanismos de autenticación.
4. El enlace SYNC se utiliza para la comunicación de alta disponibilidad entre los firewalls principales y de respaldo. No debe confundirse con las redes de los usuarios o servidores.
5. Los archivos `config.xml` de pfSense y el repositorio Git son activos relacionados, pero cumplen funciones diferentes: Git conserva versiones e historial; `XMLRPC` permite sincronizar configuraciones entre los firewalls.
6. La replicación de PostgreSQL complementa los mecanismos de respaldo, pero no los sustituye. La recuperación de información debe contemplar copias de seguridad y pruebas de restauración.
7. Los mecanismos RAIDZ2, snapshots y estrategia 3-2-1 cumplen funciones complementarias dentro de la protección de la información.

---

## 5. Resultado Esperado

El inventario establece una referencia organizada de los activos tecnológicos que componen la infraestructura NEXUS, identificando sus funciones, ubicación lógica, direccionamiento, criticidad y responsables.

Este documento sirve como base para la matriz de amenazas y vulnerabilidades (`HU-16`), el registro de riesgos (`HU-17`), la definición de controles de seguridad y la planificación de pruebas de continuidad y disponibilidad.
