# Sprint 2 — Retrospectiva del Sprint (Sprint Retrospective)

**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Iteración:** Sprint 2 — Ejecución e Infraestructura Base  
**Facilitadora:** Marilin Montes  
**Participantes:** Ricardo Cuero , Marilin Montes , José Luis Mosquera   
**Foco:** Evaluación del trabajo ejecutado, identificación de dificultades y definición de acciones de mejora para continuar la implementación y validación de los controles CID en el Sprint 3.

## 1. Análisis del equipo

| Dimensión | Hallazgo del equipo |
|---|---|
| **Práctica a mantener** | Mantener la transparencia técnica al diferenciar los controles diseñados, configurados y demostrados. Se conservan los resultados reales de las pruebas, incluyendo el incumplimiento del umbral de pérdida de paquetes en FO-10, sin presentar como satisfactorias las validaciones que no alcanzaron los criterios establecidos. También se mantiene el registro cronológico de cambios mediante CC-01 a CC-06. |
| **Dificultad técnica** | La falta de marcas de tiempo exactas durante las pruebas de conmutación impidió determinar con precisión el RTO de FO-03, FO-05 y FO-10. Además, algunas pruebas no pudieron completarse por falta de parámetros, autorizaciones o condiciones de ejecución. |
| **Dificultad de seguimiento** | Se identificó la necesidad de mantener actualizados los responsables, estimaciones, fechas y estados de las historias en GitHub Projects. La información incompleta dificulta establecer la capacidad real del equipo y medir el cumplimiento del Sprint. |
| **Riesgo de disponibilidad** | La conmutación CARP fue observada, pero FO-04 registró una pérdida del 5 % y FO-10 una pérdida del 3,33 %, resultados superiores al límite de 1 % definido en DEC-H03. Por tanto, la alta disponibilidad del gateway todavía no cumple el criterio establecido. |
| **Riesgo en servicios de red** | DHCP permanece activo únicamente en BV-FW01 y no se ha demostrado su redundancia. Los nombres internos srv1, web1 y cid-nas tampoco resolvieron en las comprobaciones registradas. |
| **Riesgo de integridad y recuperación** | La restauración de respaldos se probó en máquinas virtuales clonadas, pero no se midieron RTO/RPO y los respaldos XML disponibles no reflejan todos los cambios posteriores registrados. Asimismo, la transferencia efectiva de estados entre firewalls mediante pfsync no quedó verificada. |
| **Riesgo de seguridad** | Permanecen sin demostración la restricción SSH desde la VLAN de gestión, la VPN con MFA, la detección de modificaciones mediante FIM, la centralización de registros y la sincronización horaria. |

## 2. Resultados y aprendizajes de las pruebas

| Prueba | Resultado observado | Aprendizaje o mejora necesaria |
|---|---|---|
| FO-03 | BV-FW02 asumió el estado MASTER después de deshabilitar la WAN de BV-FW01. El RTO exacto no fue verificable. | Incorporar marcas de tiempo para medir el tiempo de recuperación. |
| FO-04 | Se recibieron 57 de 60 paquetes, con una pérdida del 5 %. | Revisar el comportamiento de CARP y repetir la prueba con el umbral de DEC-H03. |
| FO-05 | BV-FW02 asumió MASTER al deshabilitar OPT2 de BV-FW01 y se observó el retorno del firewall principal. | Completar la medición del RTO y conservar evidencia de la conmutación y el failback. |
| FO-08 | DHCP entregó direcciones en las VLAN verificadas, pero la resolución DNS interna permaneció incompleta. | Separar las validaciones DHCP y DNS, completar los registros y verificar la continuidad del servicio DHCP. |
| FO-10 | Se recibieron 58 de 60 paquetes, con una pérdida del 3,33 %, RTT medio de 2,801 ms y máximo de 6,469 ms. | El resultado no cumple el límite de pérdida de 1 %. Se requiere analizar la causa y repetir la prueba con medición temporal. |
| FO-11 | Se revisaron reglas, NAT y sincronización XMLRPC/pfsync, pero no se pudo verificar la transferencia efectiva de estados. | Diferenciar la sincronización de configuración de la sincronización de estados y demostrar ambas. |
| FO-12 | Se probó la restauración de respaldos en máquinas virtuales clonadas, pero los respaldos disponibles no reflejan todos los cambios posteriores y no se midieron RTO/RPO. | Definir la vigencia del respaldo, documentar la aceptación del punto histórico cuando corresponda y completar las mediciones de recuperación. |

**Interpretación de las pruebas:** la observación de una conmutación no demuestra por sí sola que se haya cumplido el criterio de disponibilidad. En una muestra de 60 paquetes, una pérdida representa aproximadamente 1,67 %. Por ello, para cumplir un máximo del 1 % en esa muestra se requiere recibir los 60 paquetes.

## 3. Lecciones aprendidas

- La configuración de un mecanismo de redundancia no equivale a demostrar su funcionamiento dentro de los umbrales definidos.
- Las pruebas deben tener identificados previamente el origen, destino, servicio, métrica, duración y autorización necesarios para ejecutarlas.
- La sincronización de configuración y la transferencia de estados entre firewalls son mecanismos diferentes y deben verificarse por separado.
- La disponibilidad del portal web, la disponibilidad del gateway y la continuidad de DHCP corresponden a controles diferentes y requieren pruebas independientes.
- La documentación de respaldos debe reflejar la configuración real y permitir identificar qué cambios están incluidos en cada copia.
- La trazabilidad debe relacionar cada historia de usuario con sus tareas, pruebas, evidencias y cambios asociados.
- Los estados del tablero deben actualizarse de acuerdo con los resultados reales y no únicamente con la configuración realizada.

## 4. Plan de acción de mejora para el Sprint 3

Las siguientes acciones recogen los pendientes identificados durante el Sprint 2 y los relacionan con las historias de GitHub correspondientes. Las fechas se mantienen como referencias relativas del documento de trabajo original; deben confirmarse con el calendario real del Sprint 3.

| ID | Acción de mejora | Historias relacionadas | Responsable propuesto | Compromiso | Criterio de verificación |
|---|---|---|---|---|---|
| ACC-04 | Revisar los parámetros de CARP, verificar la configuración de las tarjetas virtuales y repetir FO-10 registrando marcas de tiempo para medir la pérdida de paquetes y el RTO. | HU-19 | Ricardo Cuero / José Luis Mosquera | Día 2 del Sprint 3 | Pérdida ≤ 1 % y RTO ≤ 10 segundos, conforme a DEC-H03. |
| ACC-05 | Completar la regla SSH por el puerto 2226 en la VLAN de gestión; definir y validar la solución VPN con MFA; completar los registros DNS internos y evaluar la redundancia DHCP. | HU-18, HU-09, HU-20, HU-21 | Ricardo Cuero | Día 3 del Sprint 3 | Acceso administrativo permitido únicamente desde los orígenes autorizados; validación de VPN/MFA; resolución de srv1, web1 y cid-nas; decisión y prueba documentada de continuidad DHCP. |
| ACC-06 | Completar la centralización de registros, validar NTP, demostrar FIM y las alertas de monitoreo, y revisar la vigencia de los respaldos de configuración y su trazabilidad con los cambios registrados. | HU-11, HU-03, HU-13, HU-02, HU-12 | Marilin Montes | Día 4 del Sprint 3 | Evidencia de recepción de registros, sincronización horaria, alerta FIM y monitoreo; respaldos y cambios identificables mediante sus registros correspondientes. |
| ACC-07 | Ejecutar las pruebas pendientes de seguridad, disponibilidad, integridad y recuperación; completar la matriz de trazabilidad y consolidar los resultados y evidencias para el cierre del proyecto. | HU-14, HU-15 y demás historias pendientes | José Luis Mosquera | Cierre del Sprint 3 | Resultados registrados para las pruebas ejecutadas, hallazgos identificados, correcciones verificadas y evidencias vinculadas a las historias correspondientes. |

## 5. Seguimiento de las acciones

Para dar continuidad a los compromisos de la retrospectiva se establece que:

- Cada acción debe convertirse en tareas identificables dentro de GitHub Projects.
- Las tareas deben relacionarse con las historias de usuario correspondientes.
- Los bloqueos por falta de autorización, parámetros o recursos deben registrarse y comunicarse antes de programar una prueba.
- Las pruebas fallidas deben repetirse después de aplicar las correcciones, conservando los resultados anteriores.
- Las evidencias deben almacenarse y vincularse mediante identificadores verificables.
- El cierre de una historia debe depender de sus criterios de aceptación y de las evidencias disponibles, no de una fecha de compromiso.

**Resultado de la retrospectiva:** el Sprint 2 permitió avanzar en la configuración de la infraestructura y ejecutar pruebas iniciales de continuidad, segmentación y recuperación. Sin embargo, también dejó controles pendientes y resultados que no alcanzaron los umbrales definidos. El Sprint 3 debe concentrarse en resolver esos pendientes, completar las validaciones y consolidar la documentación final del proyecto, manteniendo la trazabilidad entre el backlog, las pruebas y las evidencias.
