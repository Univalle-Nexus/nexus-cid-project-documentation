# Sprint 1 — Retrospectiva del Sprint (Sprint Retrospective)
**Facilitador:** Facilitador Ágil (SM)  
**Foco:** Mejora continua del flujo Scrumban hacia el despliegue técnico del Sprint 2

## 1. Análisis del Equipo
| Dimensión | Hallazgo del Equipo |
| :--- | :--- |
| **Práctica a mantener** | Revisión cruzada obligatoria (`QA`) antes de cerrar historias y trazabilidad directa entre issues de GitHub (`HU-xx`) y archivos Markdown en el repositorio. |
| **Dificultad a corregir** | Desfase inicial al crear sub-issues en GitHub Projects y sincronizar cambios simultáneos sobre la rama `main`. |
| **Riesgo operativo detectado** | En el Sprint 2 cada integrante montará máquinas virtuales en su propio PC; sin imágenes ligeras ni sincronización previa de IPs se corre el riesgo de agotar RAM (`R-08`) o generar conflictos de red (`R-07`). |

## 2. Plan de Acción de Mejora para el Sprint 2
| ID Acción | Acción de Mejora Concreta | Responsable | Fecha Compromiso | Criterio de Verificación |
| :--- | :--- | :--- | :--- | :--- |
| **ACC-01** | Ejecutar `git pull origin main` antes de trabajar y separar cambios técnicos en ramas por historia (`feat/hu-xx`). | Integrante 2 (SM) | Inicio Sprint 2 | Historial Git limpio sin conflictos de fusión. |
| **ACC-02** | Usar Ubuntu Server sin entorno gráfico y respetar estrictamente las IPs del documento `direccionamiento-ip.md`. | Integrante 1 (PO) | Día 3 Sprint 2 | Interfaces VLAN y túneles WireGuard respondiendo según tabla IP. |
| **ACC-03** | Realizar ensayo de interconexión física (switch/hotspot) entre los 3 equipos anfitriones antes del cierre del Sprint 2. | Integrante 3 (QA) | Fin Sprint 2 | Handshake WireGuard estable entre Buenaventura, Cali y Guapi. |
