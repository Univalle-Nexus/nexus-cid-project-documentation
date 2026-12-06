# Sprint 1 — Retrospectiva del Sprint (Sprint Retrospective)

* **Facilitadora:** Marilin Montes 
* **Foco:** Mejora continua del flujo Scrumban y preparación para el despliegue técnico del Sprint 2.

---

## 1. Análisis del Equipo

| Dimensión | Hallazgo del equipo |
| :--- | :--- |
| **Práctica a mantener** | Realizar revisión cruzada (QA) antes de cerrar las historias de usuario y conservar la trazabilidad entre los issues de GitHub (`HU-xx`) y los archivos Markdown del repositorio. |
| **Dificultad a corregir** | Se presentaron dificultades iniciales al crear sub-issues en GitHub Projects y al sincronizar cambios simultáneos sobre la rama `main`. |
| **Riesgo operativo detectado** | Durante el Sprint 2, cada integrante trabajará con máquinas virtuales en su propio equipo. La falta de coordinación en el direccionamiento IP (`10.0.X.0/24`), el uso de imágenes pesadas y la ausencia de planificación de almacenamiento podrían generar conflictos de red o agotamiento de recursos de RAM y disco, relacionados con `R-07` y `R-08`. |

---

## 2. Plan de Acción de Mejora para el Sprint 2

| ID Acción | Acción de mejora concreta | Responsable | Fecha compromiso | Criterio de verificación |
| :---: | :--- | :--- | :---: | :--- |
| **ACC-01** | Sincronizar el repositorio mediante `git pull origin main` antes de iniciar el trabajo y desarrollar los cambios técnicos en ramas independientes por historia (`feat/hu-xx`), integrándolos mediante revisión antes de fusionar en `main`. | Marilin Montes | Inicio del Sprint 2 | Ramas de trabajo organizadas, cambios revisados e historial Git sin conflictos de integración pendientes. |
| **ACC-02** | Utilizar Ubuntu Server sin entorno gráfico cuando corresponda, configurar discos virtuales dinámicos y aprovechar almacenamiento externo cuando esté disponible. Respetar el direccionamiento y las redes definidos en `direccionamiento-ip.md`. | Ricardo Cuero | Día 3 del Sprint 2 | Máquinas virtuales configuradas con las redes y direcciones asignadas, conectividad entre los segmentos requeridos y uso controlado de RAM y almacenamiento. |
| **ACC-03** | Realizar una prueba de interconexión entre los tres equipos anfitriones, coordinando la conectividad física o de red necesaria para establecer los túneles VPN entre Buenaventura, Cali y Guapi. | José Luis Mosquera | Fin del Sprint 2 | Handshakes WireGuard activos y comunicación entre las redes de las tres sedes, de acuerdo con las rutas y reglas de acceso definidas. |

---

## 3. Compromisos de Mejora

Para el siguiente Sprint, el equipo acuerda:

1. Mantener una estrategia de ramas por historia de usuario para reducir conflictos de integración.
2. Respetar el direccionamiento IP documentado y evitar modificaciones individuales sin coordinación.
3. Optimizar los recursos de los equipos anfitriones para ejecutar los entornos virtualizados.
4. Mantener la revisión cruzada antes de integrar y cerrar historias.
5. Registrar los bloqueos y decisiones técnicas en el tablero para facilitar su seguimiento.

---

## 4. Resultado de la Retrospectiva

La retrospectiva permitió identificar oportunidades de mejora en la coordinación del equipo, el control de versiones y la preparación de los entornos de laboratorio.

Las acciones definidas buscan reducir los riesgos de integración, mejorar el flujo de trabajo Scrumban y facilitar el inicio de las actividades técnicas del Sprint 2.
