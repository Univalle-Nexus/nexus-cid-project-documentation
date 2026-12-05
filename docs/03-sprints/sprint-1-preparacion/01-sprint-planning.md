# Sprint 1 — Planeación (Sprint Planning)
**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Iteración:** Sprint 1 (Preparación y Línea Base)  
**Marco de trabajo:** Scrumban  
**Equipo:** Ricardo Cuero, Marilin Montes, José Luis Mosquera (Universidad del Valle – Sede Pacífico)  

## 1. Objetivo del Sprint
Establecer la línea base de gestión, planificación Scrumban, inventario de 11 activos críticos, arquitectura lógica bajo el esquema vigente `10.0.X.0/24` y análisis inicial de riesgos y amenazas para las sedes de Buenaventura (Hub), Cali y Guapi (Spokes), garantizando trazabilidad completa antes del despliegue en laboratorio.

## 2. Capacidad del Equipo y Políticas WIP
| Integrante | Rol Scrumban | Pilar CID Asignado | Capacidad Comprometida | Límite WIP en Curso |
| :--- | :--- | :---: | :---: | :---: |
| **Ricardo Cuero** | Responsable de Producto (PO) | Confidencialidad | 11 pts | Máx. 1 tarea |
| **Marilin Montes** | Facilitador Ágil (SM) | Integridad | 13 pts | Máx. 1 tarea |
| **José Luis Mosquera** | Líder Técnico / QA | Disponibilidad | 3 pts (+ QA) | Máx. 1 tarea |
| **Total Equipo** | — | — | **24 pts** | **Máx. 3 en curso** |

*(Nota: Las 6 historias suman 24 puntos totales: Ricardo Cuero ejecuta `HU-05` [3 pts] y `HU-08` [5 pts] = 8 pts; Marilin Montes ejecuta `HU-06` [3 pts], `HU-16` [5 pts] y `HU-17` [5 pts] = 13 pts; José Luis Mosquera ejecuta `HU-07` [3 pts] y lidera la revisión cruzada QA de las 6 historias).*

## 3. Historias Comprometidas en el Sprint 1 (6 Issues — 24 Puntos)
| ID GitHub | Historia / Tarea | Pilar | Prioridad | Estimación | Responsable | Revisor QA | Dependencia |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **HU-05** | Definir la gestión del proyecto (Ficha, alcance y roles) | Gestión | Alta | 3 pts | Ricardo Cuero | Marilin Montes | Ninguna |
| **HU-06** | Organizar el backlog y la planificación de los sprints | Gestión | Media | 3 pts | Marilin Montes | Ricardo Cuero | `HU-05` |
| **HU-07** | Identificar e inventariar los activos de la red | C/I/D | Alta | 3 pts | José Luis Mosquera | Ricardo Cuero | `HU-05` |
| **HU-08** | Documentar la arquitectura, el direccionamiento y los flujos de red | C/I/D | Urgente | 5 pts | Ricardo Cuero | José Luis Mosquera | `HU-07` |
| **HU-16** | Amenazas y vulnerabilidades (12 escenarios CID) | C/I/D | Alta | 5 pts | Marilin Montes | José Luis Mosquera | `HU-07` |
| **HU-17** | Registro y valoración de riesgos (10 riesgos técnicos/gestión) | C/I/D | Alta | 5 pts | Marilin Montes | Ricardo Cuero | `HU-07` |

## 4. Riesgos e Impedimentos Identificados al Inicio
- **Trabajo distribuido:** Al trabajar cada integrante desde su domicilio con entornos virtualizados (VirtualBox / Hyper-V), se congela el "Contrato de Red IP" bajo el esquema vigente **`10.0.X.0/24`** (`VLAN 10 Usuarios`, `VLAN 20 Servidores`, `VLAN 30 DMZ`, `VLAN 40 Gestión`) en `HU-08` para evitar conflictos de subredes al integrar los 3 equipos en el Sprint 2.
