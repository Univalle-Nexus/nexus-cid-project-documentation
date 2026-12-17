# Ficha de Gestión del Proyecto NEXUS

## 1. Datos Generales
- **Proyecto:** Implementación y Administración de una Red Corporativa Descentralizada con Enfoque en la Tríada CID.
- **Organización simulada:** Empresa del sector agroindustrial con sede principal en Buenaventura (65 usuarios, desplegada y auditada en laboratorio) y diseño lógico de expansión para sucursales en Cali (35 usuarios) y Guapi (20 usuarios), totalizando 120 usuarios proyectados.
- **Procesos críticos:** Base de datos corporativa (MySQL 9.7.4), Notificaciones/Correo SMTP TLS y Portal Web de Clientes en DMZ.
- **Metodología:** Scrumban (Sprints semanales + flujo Kanban con límites WIP).

## 2. Alcance e Interesados
- **En alcance:** Diseño topológico segmentado en 4 VLANs 802.1Q (`VLAN 10 Usuarios`, `VLAN 20 Servidores`, `VLAN 30 DMZ`, `VLAN 40 Gestión`) bajo esquema vigente `10.0.X.0/24` con política *Default-Deny*; acceso remoto administrativo cifrado OpenVPN + FreeRADIUS + TOTP; alta disponibilidad en perímetro pfSense CE 2.7.2**: CARP/`pfsync`/`XMLRPC` + Kea DHCP HA), Web Nginx + Keepalived VIP `10.0.30.10` y Base de Datos MySQL 9.7.4 GTID/TLS; almacenamiento TrueNAS SCALE (ZFS RAIDZ2, NFSv4.2, snapshots y respaldos cifrados con `age` + `SHA-256`); monitoreo Nagios Core 4.4.6, integridad AIDE 0.19.3 + `auditd`), logs centralizados `rsyslog`y sincronización horaria `Chrony`** NTP; gestión de riesgos y pruebas documentadas.
- **Exclusiones:** Intervención de infraestructura física de la Universidad del Valle; uso de datos personales o credenciales reales de producción; despliegue en nube pública comercial; despliegue físico de las sedes Cali y Guapi (se documentan como diseño lógico de expansión); actualizaciones mayores de pfSense fuera de la línea base (`2.7.2`).
- **Supuestos:** Disponibilidad de entorno virtualizado en VirtualBox 7.2.22 y conectividad local controlada para pruebas de integración y alta disponibilidad.
- **Restricciones:** Capacidad de memoria RAM limitada en el equipo anfitrión; ventanas de tiempo acotadas para pruebas conjuntas; no presentar controles configurados como demostrados sin evidencia reproducible.
- **Interesados:** Docente evaluador (Cliente / Parte interesada), organización agroindustrial simulada y Equipo de proyecto (3 integrantes).

## 3. Roles y Responsabilidades (Equipo de 3 Integrantes)

| Integrante | Rol Scrumban | Pilar CID Asignado | Responsabilidad Técnica |
| :--- | :--- | :--- | :--- |
| **Ricardo Cuero** | Responsable de Producto | **Confidencialidad** | Perímetro pfSense CE 2.7.2 (`CID-FW1`/`CID-FW2`), VLANs (`10, 20, 30, 40`), reglas *Default-Deny*, OpenVPN + FreeRADIUS + TOTP, Kea DHCP HA, TLS y endurecimiento. |
| **Marilin Montes** | Facilitador Ágil  | **Integridad** | Monitoreo **Nagios Core 4.4.6**, FIM **AIDE 0.19.3** y **`auditd`**, logs centralizados **`rsyslog`**, NTP **`Chrony`**, **AdGuard Home**, notificaciones SMTP TLS (`Postfix`), tablero Scrumban y versionamiento Git. |
| **José Luis Mosquera** | Líder Técnico /  | **Disponibilidad** | Alta disponibilidad Web (**Nginx + Keepalived** VIP `10.0.30.10`), réplica **MySQL 9.7.4** (GTID + TLS), **TrueNAS SCALE** (ZFS RAIDZ2, NFSv4.2, backups `age` + `SHA-256`, RTO/RPO) y control de calidad de pruebas. |

## 4. Criterios de Éxito del Proyecto
1. Cumplimiento de los controles mínimos exigidos en la matriz de cobertura CID con evidencia reproducible (separando explícitamente lo *Diseñado*, lo *Configurado* y lo *Demostrado*).
2. Correlación exacta entre los diagramas de arquitectura, el esquema de direccionamiento vigente (`10.0.X.0/24`), los archivos de configuración sanitizados en `09-infra-configs/` y la demostración en vivo.
3. Reducción documentada de todos los riesgos críticos y altos a niveles aceptables antes de la sustentación final.
