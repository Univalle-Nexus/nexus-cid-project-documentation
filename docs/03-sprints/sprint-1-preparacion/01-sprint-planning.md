# Sprint 1 — Planeación (Sprint Planning)
**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Iteración:** Sprint 1 (Preparación y Diseño Base)  
**Marco de trabajo:** Scrumban  
**Equipo:** 3 Integrantes (Universidad del Valle – Sede Pacífico)  

## 1. Objetivo del Sprint
Establecer la línea base de gestión, planificación Scrumban, inventario de activos, arquitectura lógica y análisis inicial de riesgos y amenazas para las sedes de Buenaventura, Cali y Guapi, garantizando trazabilidad completa antes del despliegue en laboratorio.

## 2. Capacidad del Equipo y Políticas WIP
| Integrante | Rol Scrumban | Pilar CID Asignado | Capacidad Comprometida | Límite WIP en Curso |
| :--- | :--- | :--- | :---: | :---: |
| **Integrante 1** | Responsable de Producto (PO) | Confidencialidad | 8 pts | Máx. 1 tarea |
| **Integrante 2** | Facilitador Ágil (SM) | Integridad | 8 pts | Máx. 1 tarea |
| **Integrante 3** | Líder Técnico / QA | Disponibilidad | 8 pts | Máx. 1 tarea |
| **Total Equipo** | — | — | **24 pts** | **Máx. 3 en curso** |

## 3. Historias Comprometidas en el Sprint 1 (6 Issues)
| ID GitHub | Historia / Tarea | Pilar | Prioridad | Estimación | Responsable | Revisor QA | Dependencia |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **HU-05** | Definir la gestión del proyecto (Ficha, alcance y roles) | Gestión | Alta | 3 pts | Integrante 1 | Integrante 2 | Ninguna |
| **HU-06** | Organizar el backlog y la planificación de los sprints | Gestión | Media | 3 pts | Integrante 2 | Integrante 1 | `HU-05` |
| **HU-07** | Identificar e inventariar los activos de la red | C/I/D | Alta | 3 pts | Integrante 3 | Integrante 1 | `HU-05` |
| **HU-08** | Documentar la arquitectura, el direccionamiento y los flujos de red | C/I/D | Urgente | 5 pts | Integrante 1 | Integrante 3 | `HU-07` |
| **HU-16** | Amenazas y vulnerabilidades (12 escenarios CID) | C/I/D | Alta | 5 pts | Integrante 2 | Integrante 3 | `HU-07` |
| **HU-17** | Registro y valoración de riesgos (10 riesgos técnicos/gestión) | C/I/D | Alta | 5 pts | Integrante 2 | Integrante 1 | `HU-07` |

## 4. Riesgos e Impedimentos Identificados al Inicio
- **Trabajo distribuido:** Al trabajar cada integrante desde su domicilio en VirtualBox, se congela el "Contrato de Red IP" en `HU-08` para evitar conflictos de subredes al integrar los 3 equipos en el Sprint 2.
