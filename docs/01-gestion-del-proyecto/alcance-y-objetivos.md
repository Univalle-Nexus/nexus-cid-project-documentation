# Ficha de Gestión del Proyecto — NEXUS

## 1. Datos Generales
- **Proyecto:** Implementación y Administración de una Red Corporativa Descentralizada con Enfoque en la Tríada CID.
- **Organización simulada:** Empresa del sector agroindustrial con sede principal en Buenaventura (hub) y sucursales en Cali y Guapi (spokes), 120 usuarios totales.
- **Procesos críticos:** Facturación, Correo Corporativo y Portal de Clientes.
- **Metodología:** Scrumban (Sprints semanales + flujo Kanban con límites WIP).

## 2. Alcance e Interesados
- **En alcance:** Diseño topológico Hub-and-Spoke; segmentación por VLAN (`Usuarios`, `Servidores`, `Gestión`, `DMZ`) con política *default-deny*; túneles VPN site-to-site (WireGuard) y acceso remoto administrativo con MFA; HA en perímetro (CARP/pfsync), Web (VIP) y Base de Datos (réplica); almacenamiento TrueNAS (RAIDZ1, snapshots, esquema 3-2-1); monitoreo centralizado, FIM y NTP; gestión de riesgos y pruebas documentadas.
- **Exclusiones:** Intervención de infraestructura física de la Universidad del Valle; uso de datos personales o credenciales reales de producción; despliegue en nube pública comercial.
- **Supuestos:** Disponibilidad de tres equipos anfitriones con VirtualBox y conectividad local controlada (switch físico/hotspot) para pruebas de integración.
- **Restricciones:** Capacidad de memoria RAM limitada en equipos anfitriones (8 GB–16 GB); ventanas de tiempo acotadas para pruebas conjuntas.
- **Interesados:** Docente evaluador (Cliente/Parte interesada) y Equipo de proyecto (3 integrantes).

## 3. Roles y Responsabilidades (Equipo de 3 Integrantes)
| Integrante | Rol Scrumban | Pilar CID Asignado | Responsabilidad Técnica |
| :--- | :--- | :--- | :--- |
| **[Nombre Integrante 1]** | Responsable de Producto (PO) | **Confidencialidad** | Perímetro pfSense, VLANs, reglas *default-deny*, WireGuard, VPN+MFA, TLS y endurecimiento CIS. |
| **[Nombre Integrante 2]** | Facilitador Ágil (SM) | **Integridad** | Monitoreo Zabbix, FIM/Wazuh, logs centralizados, NTP, correo (SPF/DKIM/DMARC) y versionamiento Git. |
| **[Nombre Integrante 3]** | Líder Técnico / QA | **Disponibilidad** | Alta disponibilidad Web (VIP), réplica PostgreSQL/MySQL, TrueNAS (RAIDZ1, backups 3-2-1, RTO/RPO). |

## 4. Criterios de Éxito del Proyecto
1. Cumplimiento del 100 % de los controles mínimos exigidos en la matriz de cobertura CID con evidencia reproducible.
2. Correlación exacta entre los diagramas editables, los archivos de configuración en Git y la demostración en vivo.
3. Reducción documentada de todos los riesgos críticos y altos a niveles aceptables antes de la sustentación.
