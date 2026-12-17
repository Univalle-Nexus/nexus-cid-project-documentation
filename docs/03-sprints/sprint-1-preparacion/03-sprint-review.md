# Sprint 1 — Revisión del Sprint (Sprint Review)

* **Iteración:** Sprint 1 — Preparación y Línea Base
* **Participantes:** Ricardo Cuero, Marilin Montes y José Luis Mosquera

---

## 1. Demostración y Aceptación de Historias (Definición de Terminado)

| ID GitHub | Entregable verificado en repositorio | Ruta en Git | Estado PO | Observaciones de aceptación |
| :---: | :--- | :--- | :---: | :--- |
| **HU-05** | Ficha de gestión, alcance, roles y criterios de éxito. | `docs/01-gestion-del-proyecto/alcance-y-objetivos.md` | **Aceptada** | Cumple `CA-01`; establece el alcance, los roles Scrumban y la asignación de responsabilidades. |
| **HU-06** | Tablero Scrumban con políticas WIP y backlog de 16 historias de usuario. | Tablero GitHub Projects y `docs/02-planificacion/backlog/` | **Aceptada** | Cumple `CA-02` y `CA-03`; organiza el backlog y la planificación de los tres sprints. |
| **HU-07** | Inventario de 11 activos críticos de red y servicios. | `docs/04-seguridad-y-riesgos/inventario-activos.md` | **Aceptada** | Identifica los activos `ACT-01` a `ACT-11`, con sus funciones, redes, pilares de seguridad y responsables. |
| **HU-08** | Documentación de arquitectura Hub-and-Spoke, VLAN, direccionamiento y flujos de red. | `docs/05-arquitectura-de-red/direccionamiento-ip.md` | **Aceptada** | Incluye las cuatro zonas (`VLAN 10`, `VLAN 20`, `VLAN 30` y `VLAN 40`), el esquema `10.0.X.0/24`, los túneles WireGuard y la política de control de tráfico. |
| **HU-16** | Matriz de 12 escenarios de amenazas y vulnerabilidades. | `docs/04-seguridad-y-riesgos/amenazas-vulnerabilidades.md` | **Aceptada** | Cumple `CA-05`; presenta cuatro escenarios principales por cada pilar CID y relaciona activos, amenazas, vulnerabilidades, controles y pruebas. |
| **HU-17** | Registro y valoración de 10 riesgos: 6 técnicos y 4 de gestión. | `docs/04-seguridad-y-riesgos/matriz-riesgos.md` | **Aceptada** | Cumple `CA-05` y `CA-06`; incluye valoración inherente y residual mediante la fórmula $P \times I$ y acciones de tratamiento. |

---

## 2. Indicadores de Seguimiento del Sprint 1

| Indicador | Fórmula / Fuente | Resultado Sprint 1 | Interpretación |
| :--- | :--- | :---: | :--- |
| **Cumplimiento del Sprint** | $\text{Puntos aceptados} / \text{puntos comprometidos} \times 100$ | `24 / 24 × 100 = 100 %` | Se completó el alcance de trabajo comprometido para el Sprint 1. |
| **Avance del backlog por historias** | $\text{Historias terminadas} / \text{historias totales} \times 100$ | `6 / 16 × 100 = 37,5 %` | Se completaron seis de las dieciséis historias registradas en el backlog. |
| **Avance del backlog por puntos** | $\text{Puntos aceptados} / \text{puntos totales} \times 100$ | `24 / 72 × 100 = 33,3 %` | Se completó una tercera parte de los puntos estimados para el backlog total. |
| **Trabajo bloqueado** | Tareas activas en columna `Bloqueado` | `0 activas` (1 resuelta en `< 24 h`) | Al cierre no quedaron impedimentos activos en el tablero. |
| **Tiempo de ciclo promedio** | Días desde `En curso` hasta `Hecho` | `2,3 días` | El tiempo promedio registrado para completar las tareas fue de 2,3 días. |
| **Tasa de aceptación** | $\text{Historias aceptadas} / \text{historias revisadas} \times 100$ | `6 / 6 × 100 = 100 %` | Las seis historias comprometidas fueron aceptadas en la revisión del Sprint. |
| **Cobertura CID inicial** | Escenarios principales documentados por pilar | `C: 4` \| `I: 4` \| `D: 4` | Las matrices presentan cuatro escenarios principales para cada pilar de la tríada CID. |

---

## 3. Resultado de la Revisión

El Sprint 1 finalizó con las seis historias comprometidas aceptadas y sus respectivos entregables documentados. Se estableció una línea base para la gestión del proyecto, el inventario de activos, la arquitectura lógica, la identificación de amenazas y vulnerabilidades y la valoración de riesgos.

De las 16 historias registradas en el backlog, seis quedaron completadas y las diez restantes continúan en la planificación de los siguientes sprints.

---

## 4. Decisiones para el Siguiente Sprint

* Utilizar el direccionamiento documentado en `HU-08` como referencia para la configuración de los entornos.
* Mantener la trazabilidad entre las historias de usuario y los archivos de documentación.
* Aplicar revisión cruzada antes de integrar cambios en la rama principal.
* Considerar los riesgos de integración de redes y disponibilidad de recursos identificados durante la planeación.
* Continuar con las actividades técnicas previstas para el Sprint 2.

---

## 5. Conclusión

El Sprint 1 cumplió el **100 %** de los puntos comprometidos y dejó organizada la línea base documental necesaria para continuar con el desarrollo técnico de NEXUS.
