# Sprint 3 — Planeación (Sprint Planning)

* **Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID
* **Iteración:** Sprint 3 (Validación)
* **Marco de trabajo:** Scrumban
* **Equipo:** Ricardo Cuero, Marilin Montes y José Luis Mosquera (Universidad del Valle – Sede Pacífico)
* **Hito:** «Sprint 3 - Validación» — *Fase de validaciones y comprobaciones* — fecha límite: 19 de diciembre de 2026
* **Punto de partida:** cierre del hito del Sprint 2 (5-dic-2026). La revisión y la retrospectiva del Sprint 2 registraron los acuerdos de continuidad, con corte técnico al 15-dic-2026.

---

## 1. Objetivo del Sprint

Validar con pruebas y evidencias verificables los controles de seguridad implementados en NEXUS, para comprobar su funcionamiento y su aporte a la confidencialidad, la integridad y la disponibilidad de la infraestructura. También se consolidan la documentación técnica, los resultados y las evidencias que sustentan el proyecto.

El Sprint incluye además:

* **Criterios trasladados del Sprint 2:** cerrar con prueba y evidencia los criterios pendientes de `HU-02`, `HU-09`, `HU-10` y `HU-12`, o documentarlos como riesgo residual.
* **Verificaciones granulares:** completar las listas de tareas de `HU-18` a `HU-24`, cuyo alcance se integra en las historias principales del Sprint 2.
* **Sustentación:** preparar la presentación, la demostración del incremento funcional y el ensayo de la sustentación.

> *Un control sin evidencia verificable no se declara implementado, y ninguna historia pasa a `Completado` sin evidencia sanitizada vinculada a su ficha de prueba.*

---

## 2. Capacidad del Equipo y Políticas WIP

| Integrante | Rol Scrumban | Pilar CID asignado | Responsabilidad en el Sprint | Límite WIP en curso |
| :--- | :--- | :---: | :--- | :---: |
| **Ricardo Cuero** | Responsable de Producto (PO) | Confidencialidad | Criterios trasladados de `HU-09` y `HU-10`; acciones `ACC-04` (con José Luis Mosquera) y `ACC-05`. | Máx. 1 tarea |
| **Marilin Montes** | Facilitadora Ágil (SM) | Integridad | Criterios trasladados de `HU-12`; seguimiento del tablero; acción `ACC-06`. | Máx. 1 tarea |
| **José Luis Mosquera** | Líder Técnico / QA | Disponibilidad | `HU-14`; criterios trasladados de `HU-02`; revisión cruzada QA; acciones `ACC-04` y `ACC-07`. | Máx. 1 tarea |
| **Equipo completo** | — | — | `HU-15` (documentación y sustentación). | **Máx. 3 tareas en curso** |

### Estimaciones de referencia

El tablero no registra un campo de estimación. Las cifras siguientes provienen de la distribución del backlog definida en el Sprint 1 y se usan solo como referencia:

* **Planificadas para el Sprint 3:** `HU-14` (`4 pts`) y `HU-15` (`3 pts`) = **`7 pts`**. Las otras historias que el backlog asignaba al Sprint 3 (`HU-03`, `HU-04` y `HU-13`) se ejecutaron en el Sprint 2.
* **Trasladadas del Sprint 2:** `HU-09` (`5 pts`), `HU-10` (`5 pts`) y `HU-12` (`3 pts`) = **`13 pts`**. `HU-02` no tiene estimación registrada.
* **Historias granulares (`HU-18` a `HU-24`):** sin estimación.

### Políticas del tablero (definidas en el Sprint 1)

| Columna | Límite WIP | Política de entrada y salida |
| :--- | :---: | :--- |
| **Pendiente (Sprint)** | Máx. 6 tareas | Historias comprometidas con criterios de aceptación definidos. |
| **En curso** | 1 por integrante | Cada integrante trabaja una sola historia a la vez. |
| **Revisión / QA** | Máx. 2 tareas | Verificación cruzada por un integrante distinto del autor. |
| **Bloqueado** | Sin límite | Impedimentos técnicos o dependencias; requiere acción de la Facilitadora en menos de 24 h. |
| **Hecho / Completado** | Sin límite | Lista de tareas completa, enlace al cambio correspondiente y aprobación explícita del PO/QA. |

---

## 3. Historias Comprometidas

### 3.1 Historias del hito

`HU-14` y `HU-15` forman parte del hito desde el 22-nov-2026. `HU-18` se incorporó el 5-dic y `HU-19` a `HU-24` el 6-dic, trasladadas desde el hito del Sprint 2.

| ID | Historia de usuario | Pilar | Historia principal relacionada | Estimación | Tareas | Criterio de aceptación y estado registrado al inicio |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **HU-14** | Validar los controles de seguridad mediante pruebas y evidencias. | C / I / D | — | `4 pts` | 14 | Controles evaluados con casos de prueba, resultados esperados y obtenidos, evidencias, hallazgos, acciones correctivas y re-pruebas; cobertura CID, matriz de riesgos actualizada, métricas e informe de validación. |
| **HU-15** | Documentar los resultados y preparar la sustentación del proyecto. | Transversal | — | `3 pts` | 13 | Documentación técnica, resultados y evidencias consolidados; informe final, presentación, demostración y ensayo de la sustentación. |
| **HU-18** | Acceso administrativo. | C | `HU-09` | — | 8 | Acceso administrativo a los equipos de red restringido desde la VLAN de gestión. Estado registrado: bloqueado; la regla de reenvío SSH hacia MGMT por el puerto `2226` está pendiente. |
| **HU-19** | Alta disponibilidad del gateway mediante CARP. | D | `HU-01` | — | 9 | FW2 asume la VIP cuando falla FW1 y la pérdida de paquetes no supera el **1 %**. Estado registrado: `FO-10` midió una pérdida del **3,33 %**. |
| **HU-20** | Configuración del servicio DHCP. | D | `HU-01` | — | 8 | Los clientes autorizados reciben una dirección válida y los parámetros de red. Estado registrado: Kea activo en FW1, sin alta disponibilidad demostrada. |
| **HU-21** | Configuración del servicio DNS interno. | D | `HU-01` | — | 8 | Los clientes autorizados resuelven los nombres internos documentados. Estado registrado: `srv1`, `web1` y `cid-nas` no resolvían. |
| **HU-22** | Sincronización de configuración y estados entre firewalls. | I / D | `HU-01` | — | 7 | Los cambios y estados se reflejan en el firewall secundario y se demuestran con pruebas. Estado registrado: transferencia de estados sin verificar. |
| **HU-23** | Protección del almacenamiento mediante RAIDZ2. | I / D | `HU-02` | — | 6 | Pool operativo, con evidencia de su estado y de las verificaciones. Estado registrado: falta evidencia actual de SMART y de *scrub*. |
| **HU-24** | Logs y NTP. | I | `HU-11` | — | 8 | Los eventos de los equipos se reciben en el sistema central con marcas de tiempo consistentes. Estado registrado: sin centralización demostrada ni evidencia de NTP. |

### 3.2 Criterios trasladados del Sprint 2

La revisión del Sprint 2 dejó cuatro historias como no terminadas. Sus criterios pendientes pasan a este Sprint:

| ID | Historia de usuario | Control | Estimación | Responsable | Criterios pendientes (corte del 15-dic-2026) |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **HU-02** | Validar la recuperación de respaldos. | `C7` | Sin estimación | José Luis Mosquera | Copia remota y copia offline (estrategia 3-2-1-1-0); recuperación integral del entorno y RTO operativo; verificación periódica automatizada de la restauración. |
| **HU-09** | Proteger los accesos administrativos mediante mínimo privilegio. | `C3` | `5 pts` | Ricardo Cuero | Inicio de sesión TOTP reciente; auditoría global de exclusividad administrativa; MFA en SSH y en la GUI; VPN/MFA redundante en FW2. |
| **HU-10** | Proteger las comunicaciones y los datos mediante cifrado. | `C2` | `5 pts` | Ricardo Cuero | Cifrado de NFS y rsyslog en tránsito, de los discos virtuales y de los datasets `web` y `svc`; distribución de la CA interna a los clientes. |
| **HU-12** | Controlar y versionar los cambios de configuración de la infraestructura. | Transversal | `3 pts` | Marilin Montes | Vincular cada cambio con su responsable, su revisión y su evidencia; excluir los secretos; demostrar la recuperación de una versión anterior. |

* **Seguimiento operativo de historias aceptadas:** extender AIDE más allá de `CID-MGMT` si se requiere (`HU-03`); incorporar TrueNAS al colector y formalizar la retención y la protección de los registros (`HU-11`); atender las alertas `WEB2 HTTPS` (WARNING) y `WEB2 NFS` (CRITICAL) y capturar el correo de notificación (`HU-13`).

---

## 4. Acciones de Mejora Comprometidas (Retrospectiva del Sprint 2)

| ID | Acción | Historias | Responsable | Compromiso | Criterio de verificación |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **ACC-04** | Revisar los parámetros de CARP y las tarjetas de red virtuales de los firewalls; repetir `FO-10` con marcas de tiempo precisas y verificar por separado XMLRPC y pfsync. | `HU-01` | Ricardo Cuero / José Luis Mosquera | Día 2 del Sprint 3 | Pérdida de paquetes ≤ 1 %, RTO ≤ 10 s y transferencia de estados con pfsync demostrada. |
| **ACC-05** | Completar y validar la regla SSH por el puerto `2226` hacia la VLAN 40; demostrar la VPN con MFA (OpenVPN + FreeRADIUS + TOTP); completar los registros DNS internos (`srv1`, `web1` y `cid-nas`) y probar la continuidad de Kea DHCP. | `HU-09`, `HU-01` | Ricardo Cuero | Día 3 del Sprint 3 | Acceso administrativo restringido por origen y puerto; autenticación VPN/MFA validada; resolución DNS interna operativa y continuidad DHCP verificada. |
| **ACC-06** | Completar el cifrado de los canales internos; validar la centralización de registros (rsyslog) y la hora (chrony); demostrar las alertas de integridad de archivos (AIDE / Wazuh) y de monitoreo (Nagios), y auditar la vigencia de los respaldos midiendo RTO/RPO. | `HU-10`, `HU-11`, `HU-03`, `HU-13`, `HU-02`, `HU-12` | Marilin Montes | Día 4 del Sprint 3 | Tráfico cifrado evidenciado; registros recibidos con hora sincronizada; alertas activas; respaldos con `SHA-256` y RTO/RPO medidos. |
| **ACC-07** | Depurar el tablero manteniendo solo las historias activas; ejecutar las pruebas pendientes de validación integral y consolidar la trazabilidad y las evidencias para la sustentación. | `HU-14`, `HU-15` | José Luis Mosquera | Cierre del Sprint 3 | 100 % de las fichas de prueba con evidencia real vinculada; hallazgos cerrados o documentados como riesgo residual; paquete de sustentación listo. |

### Reglas de seguimiento acordadas

* **Trazabilidad en el tablero:** cada acción (`ACC-04` a `ACC-07`) se desglosa en subtareas verificables vinculadas a su historia.
* **Gestión temprana de bloqueos:** la falta de parámetros, puertos o autorizaciones se reporta antes de programar la prueba.
* **Historial íntegro de re-pruebas:** las pruebas fuera de umbral (`FO-04` y `FO-10`) se repiten tras corregir, conservando el registro del fallo inicial y el de la validación posterior.
* **Criterio estricto de cierre:** ninguna historia pasa a `Completado` sin evidencia sanitizada vinculada a su ficha de prueba.

---

## 5. Riesgos e Impedimentos Identificados al Inicio

* **Sincronización de configuración entre firewalls:** XMLRPC está detenido para no sobrescribir la regla NAT que mantiene el acceso a FW2 (`HU-22`, `ACC-04`).
* **Alertas abiertas en el monitoreo:** `WEB2 HTTPS` en WARNING y `WEB2 NFS` en CRITICAL (`HU-13`).
* **Puntos únicos de falla del laboratorio (`R-08`):** un solo hipervisor concentra las máquinas virtuales, y la VPN con MFA solo opera en FW1.
* **Recuperación sin métricas completas (`R-05`):** no hay réplica remota ni copia offline, y los RTO/RPO de MySQL y el RTO de DNS no están medidos.
* **Historias duplicadas (`R-09`):** las historias granulares `HU-18` a `HU-24` repiten verificaciones de las historias principales. Si no se concilian, el avance del tablero no reflejará el trabajo real.
* **Exposición de secretos (`R-10`):** las configuraciones que se versionen deben publicarse sanitizadas, sin contraseñas, llaves privadas ni semillas TOTP.

---

## 6. Definición de Terminado (Definition of Done)

Una historia pasa a `Completado` cuando cumple todos los criterios siguientes:

1. **Control demostrado:** el control pasa de *configurado* a *demostrado* mediante una prueba reproducible.
2. **Umbrales cumplidos:** se satisfacen los umbrales aplicables, como la pérdida de paquetes ≤ 1 % en la conmutación CARP.
3. **Evidencia vinculada:** la ficha de prueba (`PT-xx`) registra el resultado esperado y el obtenido, y enlaza una evidencia fechada y sanitizada (`EV-…`).
4. **Lista de tareas completa** y aprobación explícita del PO/QA.
5. **Transparencia:** todo bloqueo, desviación o prueba parcial queda documentado en la revisión del Sprint y en las matrices del proyecto.

---

## 7. Entregables Esperados

| Historia | Entregable |
| :---: | :--- |
| **HU-14** | Informe de validación con casos de prueba (resultado esperado y obtenido), evidencias (capturas, registros y salidas de comandos), hallazgos y acciones correctivas, cobertura de los pilares CID, matriz de riesgos y amenazas actualizada y métricas de seguimiento. |
| **HU-15** | Documentación técnica final con arquitectura y diagramas de red, controles implementados, registro de riesgos, matriz de amenazas y vulnerabilidades, casos de prueba, evidencias, métricas y riesgos residuales. También el informe final, la presentación, la demostración y el ensayo de la sustentación. |
| **HU-18 a HU-24** | Evidencia de cada verificación de su lista: acceso administrativo, conmutación CARP, DHCP, DNS interno, sincronización entre firewalls, estado del pool RAIDZ2, registros centralizados y NTP. |
| **HU-02, HU-09, HU-10 y HU-12** | Evidencia de los criterios trasladados o su registro como riesgo residual. |

---

## 8. Criterio de Cierre del Sprint

El Sprint se considera completado cuando:

* las historias del hito cumplen la Definición de Terminado;
* los criterios trasladados del Sprint 2 quedan demostrados o documentados como riesgo residual;
* la documentación técnica final y el paquete de sustentación quedan listos, con el estado de cada control respaldado por su evidencia.
