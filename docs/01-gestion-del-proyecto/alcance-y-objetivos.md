# Ficha de Gestión del Proyecto — NEXUS

## 1. Datos Generales
- **Proyecto:** Implementación y Administración de una Red Corporativa Descentralizada con Enfoque en la Tríada CID.
- **Organización simulada:** Empresa del sector agroindustrial con sede principal en Buenaventura (Hub) y sucursales en Cali y Guapi (Spokes), 120 usuarios totales.
- **Procesos críticos:** Facturación, Correo Corporativo y Portal de Clientes.
- **Metodología:** Scrumban (Sprints semanales + flujo Kanban con límites WIP).

## 2. Alcance e Interesados
- **En alcance:** Diseño topológico Hub-and-Spoke; segmentación por VLAN (`VLAN 10 Usuarios`, `VLAN 20 Servidores`, `VLAN 30 DMZ`, `VLAN 40 Gestión`) bajo esquema vigente `10.0.X.0/24` con política *default-deny*; túneles VPN site-to-site (WireGuard) y acceso remoto administrativo con MFA; alta disponibilidad en perímetro (CARP/pfsync/XMLRPC), Web (Nginx + Keepalived VIP) y Base de Datos (réplica); almacenamiento TrueNAS (RAIDZ2, snapshots, esquema 3-2-1); monitoreo centralizado, FIM y NTP; gestión de riesgos y pruebas documentadas.
- **Exclusiones:** Intervención de infraestructura física de la Universidad del Valle; uso de datos personales o credenciales reales de producción; despliegue en nube pública comercial; WebFilter y actualizaciones mayores de pfSense fuera de la línea base (`2.7.2`).
- **Supuestos:** Disponibilidad de tres equipos anfitriones virtualizados y conectividad local controlada (switch físico/hotspot) para pruebas de integración inter-sede.
- **Restricciones:** Capacidad de memoria RAM limitada en equipos anfitriones (8 GB–24 GB); ventanas de tiempo acotadas para pruebas conjuntas; no presentar controles configurados como demostrados sin evidencia reproducible.
- **Interesados:** Docente evaluador (Cliente / Parte interesada), organización agroindustrial simulada (120 usuarios) y Equipo de proyecto (3 integrantes).

## 3. Roles y Responsabilidades (Equipo de 3 Integrantes)
| Integrante | Rol Scrumban | Pilar CID Asignado | Responsabilidad Técnica |
| :--- | :--- | :--- | :--- |
| **ricardo cuero ** | Responsable de Producto | **Confidencialidad** | Perímetro pfSense (`BV-FW01/02`, `CA-FW01`, `GU-FW01`), VLANs (`10, 20, 30, 40`), reglas *default-deny*, WireGuard, VPN+MFA, TLS y endurecimiento. |
| **[Marilin montes ]** | Facilitador Ágil (SM) | **Integridad** | Monitoreo Zabbix, FIM/Wazuh, logs centralizados, NTP, correo (`BV-MAIL` con SPF/DKIM/DMARC), tablero Scrumban y versionamiento Git. |
| **[Jose luis Mosquera]** | Líder Técnico / QA | **Disponibilidad** | Alta disponibilidad Web (Nginx/Keepalived VIP), réplica PostgreSQL, TrueNAS (`BV-NAS01` RAIDZ2, backups 3-2-1, RTO/RPO) y control de calidad de pruebas. |

## 4. Criterios de Éxito del Proyecto
1. Cumplimiento del 100 % de los controles mínimos exigidos en la matriz de cobertura CID con evidencia reproducible (separando explícitamente lo *Diseñado*, lo *Configurado* y lo *Demostrado*).
2. Correlación exacta entre los diagramas editables, el esquema de direccionamiento vigente (`10.0.X.0/24`), los archivos de configuración sanitizados en Git y la demostración en vivo.
3. Reducción documentada de todos los riesgos críticos y altos a niveles aceptables antes de la sustentación final.
