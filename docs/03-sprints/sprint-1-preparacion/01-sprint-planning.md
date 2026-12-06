# Sprint 1 — Planeación (Sprint Planning)

* **Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID
* **Iteración:** Sprint 1 (Preparación y Línea Base)
* **Marco de trabajo:** Scrumban
* **Equipo:** Ricardo Cuero, Marilin Montes y José Luis Mosquera (Universidad del Valle – Sede Pacífico)

---

## 1. Objetivo del Sprint

Establecer la línea base de gestión y planificación Scrumban del proyecto NEXUS, incluyendo el inventario de 11 activos críticos, la arquitectura lógica y el direccionamiento de red bajo el esquema vigente `10.0.X.0/24`, así como la identificación inicial de amenazas, vulnerabilidades y riesgos para las sedes de Buenaventura (Hub), Cali y Guapi (Spokes).

El objetivo es dejar organizada y documentada la base de referencia del proyecto, garantizando la trazabilidad entre las historias de usuario, los activos identificados, la arquitectura propuesta y los riesgos asociados, antes de avanzar con el despliegue técnico en el laboratorio.

---

## 2. Capacidad del Equipo y Políticas WIP

| Integrante | Rol Scrumban | Pilar CID asignado | Capacidad comprometida | Límite WIP en curso |
| :--- | :--- | :---: | :---: | :---: |
| **Ricardo Cuero** | Responsable de Producto (PO) | Confidencialidad | `8 pts` | Máx. 1 tarea |
| **Marilin Montes** | Facilitadora Ágil (SM) | Integridad | `13 pts` | Máx. 1 tarea |
| **José Luis Mosquera** | Líder Técnico / QA | Disponibilidad | `3 pts` (+ revisión QA) | Máx. 1 tarea |
| **Total del equipo** | — | — | **`24 pts`** | **Máx. 3 tareas en curso** |

### Distribución de los puntos comprometidos

* **Ricardo Cuero:** `HU-05` (`3 pts`) y `HU-08` (`5 pts`) = **`8 pts`**.
* **Marilin Montes:** `HU-06` (`3 pts`), `HU-16` (`5 pts`) y `HU-17` (`5 pts`) = **`13 pts`**.
* **José Luis Mosquera:** `HU-07` (`3 pts`) y liderazgo de la revisión cruzada QA de las seis historias.

> *Nota: La revisión QA es una responsabilidad transversal y no se contabiliza como una historia adicional dentro de los 24 puntos comprometidos.*

---

## 3. Historias Comprometidas en el Sprint 1 (6 Issues — 24 Puntos)

| ID GitHub | Historia / Tarea | Pilar | Prioridad | Estimación | Responsable | Revisor QA | Dependencia |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- | :---: |
| **HU-05** | Definir la gestión del proyecto (ficha, alcance y roles). | Gestión | Alta | `3 pts` | Ricardo Cuero | Marilin Montes | Ninguna |
| **HU-06** | Organizar el backlog y la planificación de los sprints. | Gestión | Media | `3 pts` | Marilin Montes | Ricardo Cuero | `HU-05` |
| **HU-07** | Identificar e inventariar los activos de la red. | C / I / D | Alta | `3 pts` | José Luis Mosquera | Ricardo Cuero | `HU-05` |
| **HU-08** | Documentar la arquitectura, el direccionamiento y los flujos de red. | C / I / D | Urgente | `5 pts` | Ricardo Cuero | José Luis Mosquera | `HU-07` |
| **HU-16** | Elaborar la matriz de amenazas y vulnerabilidades (12 escenarios CID). | C / I / D | Alta | `5 pts` | Marilin Montes | José Luis Mosquera | `HU-07` |
| **HU-17** | Elaborar el registro y la valoración de riesgos (10 riesgos técnicos y de gestión). | C / I / D | Alta | `5 pts` | Marilin Montes | Ricardo Cuero | `HU-07` |

* **Total comprometido:** 6 historias de usuario y **24 puntos**.

---

## 4. Riesgos e Impedimentos Identificados al Inicio

* **Trabajo distribuido:** Al trabajar los integrantes desde equipos y ubicaciones diferentes, la integración de los entornos virtualizados puede generar conflictos de direccionamiento y conectividad.
* **Unificación del direccionamiento:** Se establece como referencia el esquema vigente `10.0.X.0/24`, con `VLAN 10` (Usuarios), `VLAN 20` (Servidores), `VLAN 30` (DMZ) y `VLAN 40` (Gestión), documentado en `HU-08`.
* **Compatibilidad de entornos:** La utilización de plataformas de virtualización como VirtualBox o Hyper-V requiere coordinar las configuraciones de red para facilitar la integración de las sedes durante el Sprint 2.
* **Disponibilidad de recursos:** La ejecución simultánea de máquinas virtuales puede consumir los recursos de memoria RAM y almacenamiento de los equipos anfitriones. Este riesgo se relaciona con `R-08`.

---

## 5. Entregables Esperados

Al finalizar el Sprint 1 se espera contar con los siguientes documentos y elementos de planificación:

| Historia | Entregable |
| :---: | :--- |
| **HU-05** | Ficha de gestión, alcance, roles y criterios de éxito del proyecto. |
| **HU-06** | Backlog organizado, tablero Scrumban y planificación de los sprints. |
| **HU-07** | Inventario de 11 activos críticos. |
| **HU-08** | Documentación de arquitectura lógica, direccionamiento y flujos de red. |
| **HU-16** | Matriz de 12 escenarios de amenazas y vulnerabilidades. |
| **HU-17** | Registro de 10 riesgos técnicos y de gestión, con valoración inherente y residual. |

---

## 6. Criterio de Cierre del Sprint

El Sprint se considera completado cuando las seis historias comprometidas cuentan con sus entregables documentados, revisión cruzada y aceptación conforme a sus criterios de aceptación.

La documentación debe mantener coherencia entre el inventario de activos, la arquitectura de red, la matriz de amenazas y vulnerabilidades y el registro de riesgos.
