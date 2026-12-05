# Sprint 2 — Planeación (Sprint Planning)
**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Iteración:** Sprint 2 (Ejecución e Infraestructura Base)  
**Marco de trabajo:** Scrumban  
**Equipo:** Ricardo Cuero (PO), Marilin Montes (SM), José Luis Mosquera (Líder Técnico / QA)  

## 1. Objetivo del Sprint
Desplegar la infraestructura perimetral en alta disponibilidad (`BV-FW01` / `BV-FW02` con CARP/pfsync/XMLRPC), implementar la segmentación por VLAN (`10, 20, 30, 40`) bajo el esquema vigente `10.0.X.0/24`, configurar los servicios core (DHCP, DNS, almacenamiento `TrueNAS RAIDZ2`, clúster Web `Nginx + Keepalived`), establecer el control de cambios en Git y ejecutar las primeras pruebas verificables de conmutación y continuidad.

## 2. Capacidad del Equipo y Políticas WIP
| Integrante | Rol Scrumban | Pilar CID Asignado | Capacidad Comprometida | Límite WIP en Curso |
| :--- | :--- | :---: | :---: | :---: |
| **Ricardo Cuero** | Responsable de Producto (PO) | Confidencialidad | 18 pts (`HU-01`, `HU-09`, `HU-10`) | Máx. 1 tarea |
| **Marilin Montes** | Facilitador Ágil (SM) | Integridad | 8 pts (`HU-11`, `HU-12`) | Máx. 1 tarea |
| **José Luis Mosquera** | Líder Técnico / QA | Disponibilidad | 5 pts (`HU-13` + Ejecución QA) | Máx. 1 tarea |
| **Total Equipo** | — | — | **31 pts** | **Máx. 3 en curso** |

## 3. Historias Comprometidas en el Sprint 2 (6 Issues en Milestone `Sprint 2 - Ejecución`)
| ID GitHub | Historia / Tarea | Pilar | Prioridad | Estimación | Responsable | Revisor QA | Dependencia |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **HU-01** | Implementar la segmentación de la red corporativa | C | Urgente | 8 pts | Ricardo Cuero | José Luis Mosquera | `HU-08` |
| **HU-09** | Proteger los accesos administrativos mediante mínimo privilegio | C / I | Alta | 5 pts | Ricardo Cuero | Marilin Montes | `HU-01` |
| **HU-10** | Proteger las comunicaciones y los datos mediante cifrado | C / I | Alta | 5 pts | Ricardo Cuero | José Luis Mosquera | `HU-01` |
| **HU-11** | Garantizar la integridad de los registros y la sincronización horaria | I | Media | 5 pts | Marilin Montes | Ricardo Cuero | `HU-01` |
| **HU-12** | Controlar y versionar los cambios de configuración de la infraestructura | I | Alta | 3 pts | Marilin Montes | José Luis Mosquera | `HU-05` |
| **HU-13** | Implementar mecanismos de monitoreo y continuidad de los servicios críticos | D / I | Alta | 5 pts | José Luis Mosquera | Ricardo Cuero | `HU-01`, `HU-07` |

## 4. Criterios Técnicos de Aceptación y Umbrales Internos
- **Separación de estados:** Distinguir estrictamente lo *Diseñado*, lo *Configurado* y lo *Demostrado* (ningún control se reporta como cerrado sin evidencia reproducible).
- **Umbral de Alta Disponibilidad (`DEC-H03` aprobado el 20-11-2026):** En conmutación CARP del perímetro (`BV-FW01` ↔ `BV-FW02`), el objetivo interno de pérdida de paquetes es **≤ 1 %** con tiempo de recuperación (**RTO**) **≤ 10 s**.
- **Sanitización (`CA-09`):** Todo respaldo XML o configuración subida a GitHub debe estar libre de contraseñas, llaves privadas o secretos.
