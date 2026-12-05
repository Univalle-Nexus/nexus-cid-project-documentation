# Sprint 1 — Revisión del Sprint (Sprint Review)
**Iteración:** Sprint 1 — Preparación y Línea Base  
**Participantes:** Ricardo Cuero (PO), Marilin Montes (SM), José Luis Mosquera (Líder Técnico / QA)  

## 1. Demostración y Aceptación de Historias (Definición de Terminado)
| ID GitHub | Entregable Verificado en Repositorio | Ruta en Git | Estado PO | Observaciones de Aceptación |
| :--- | :--- | :--- | :---: | :--- |
| **HU-05** | Ficha de gestión, alcance, roles y criterios de éxito | `docs/01-gestion-del-proyecto/alcance-y-objetivos.md` | **Aceptada** | Cumple `CA-01`; roles Scrumban y pilares CID definidos. |
| **HU-06** | Tablero Scrumban con políticas WIP y backlog de 16 HUs | Tablero GitHub Projects + `docs/02-planificacion/backlog/` | **Aceptada** | Cumple `CA-02` y `CA-03`; 3 sprints planificados. |
| **HU-07** | Inventario de 11 activos críticos de red y servicios | `docs/04-seguridad-y-riesgos/inventario-activos.md` | **Aceptada** | Activos (`ACT-01` a `ACT-11`) clasificados por sede, criticidad y dueño. |
| **HU-08** | Arquitectura Hub-and-Spoke, VLANs, IPs y matriz de flujos | `docs/05-arquitectura-de-red/direccionamiento-ip.md` | **Aceptada** | Incluye 4 zonas (`VLAN 10/20/30/40`), esquema `10.0.X.0/24`, túneles WireGuard y *default-deny*. |
| **HU-16** | Matriz de 12 escenarios de amenaza y vulnerabilidad | `docs/04-seguridad-y-riesgos/amenazas-vulnerabilidades.md` | **Aceptada** | Cumple `CA-05` (4 escenarios por cada pilar CID). |
| **HU-17** | Registro de 10 riesgos (6 técnicos y 4 de gestión) | `docs/04-seguridad-y-riesgos/matriz-riesgos.md` | **Aceptada** | Cumple `CA-05` y `CA-06`; valoración $P \times I$ y residual. |

## 2. Indicadores de Seguimiento del Sprint 1
| Indicador | Fórmula / Fuente | Resultado Sprint 1 | Interpretación |
| :--- | :--- | :---: | :--- |
| **Cumplimiento del sprint** | Puntos aceptados / comprometidos × 100 | `24 / 24 × 100 = 100 %` | Se completó el 100 % del alcance documental planificado. |
| **Avance del backlog** | Historias terminadas / totales × 100 | `6 / 16 × 100 = 37.5 %` (24/72 pts) | Línea base aprobada; las 10 historias técnicas pasan a Sprints 2 y 3. |
| **Trabajo bloqueado** | Tareas activas en columna `Bloqueado` | `0 activas` (1 resuelta < 24 h) | Flujo limpio sin impedimentos abiertos al cierre. |
| **Tiempo de ciclo promedio** | Días desde `En curso` hasta `Hecho` | `2.3 días` | Ritmo constante cumpliendo límite WIP de 1 tarea por integrante. |
| **Tasa de aceptación** | Historias aceptadas sin retrabajo / revisadas | `6 / 6 = 100 %` | Criterios de aceptación claros desde la planeación. |
| **Cobertura CID inicial** | Pilares analizados en riesgos y amenazas | `C: 100 % | I: 100 % | D: 100 %` | Cobertura equilibrada en las matrices del Sprint 1. |
