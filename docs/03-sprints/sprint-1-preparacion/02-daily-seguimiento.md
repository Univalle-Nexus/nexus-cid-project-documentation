# Sprint 1 — Bitácora de Reuniones Breves y Seguimiento (Daily Scrumban)
**Tablero de control:** GitHub Projects (`Univalle-Nexus / Proyecto NEXUS`)

## Sesión 1 — Arranque, Estructura y Backlog
- **Integrante 1 (PO):** Creó estructura de carpetas en el repositorio y redactó la Ficha de Gestión (`HU-05`). Sin bloqueos.
- **Integrante 2 (SM):** Configuró el tablero Scrumban con columnas (`Backlog`, `Pendiente`, `En curso`, `QA`, `Bloqueado`, `Hecho`), límites WIP y organizó las 16 historias (`HU-06`).
- **Integrante 3 (QA):** Inició el levantamiento de activos de hardware, red, servidores y almacenamiento para Buenaventura, Cali y Guapi (`HU-07`).
- **Acuerdo técnico:** Estandarizar subredes `10.10.10.0/24` (Usuarios BV), `10.10.20.0/24` (Servidores), `10.10.30.0/24` (Gestión), `10.10.40.0/24` (DMZ), `10.20.10.0/24` (Cali) y `10.30.10.0/24` (Guapi).

## Sesión 2 — Arquitectura y Matrices de Riesgo/Amenazas
- **Integrante 1 (PO):** Documentó topología Hub-and-Spoke, túneles WireGuard (`10.255.1.0/30`, `10.255.2.0/30`) y matriz de 10 flujos *default-deny* (`HU-08`), moviendo la tarjeta a `QA`.
- **Integrante 2 (SM):** Elaboró los 12 escenarios de amenazas/vulnerabilidades (`HU-16`) y los 10 riesgos con cálculo $P \times I$ (`HU-17`).
- **Integrante 3 (QA):** Finalizó el inventario de 11 activos (`HU-07`) con criticidad y responsables, y validó coherencia de IPs contra `HU-08`.
- **Impedimento resuelto:** Ajuste en la vinculación de sub-issues en GitHub Projects (`HU-08` como tarea hija de `HU-01` ejecutada en Sprint 1); resuelto en menos de 24 horas.

## Sesión 3 — Revisión Cruzada y Cierre Documental
- **Equipo completo:** Verificación de ausencia de secretos en commits (`CA-09`), validación de enlaces en issues de GitHub y preparación de evidencias para la Sprint Review.
