# Sprint 3 — Retrospectiva del Sprint (Sprint Retrospective)

* **Facilitadora:** Marilin Montes
* **Equipo:** Ricardo Cuero, Marilin Montes y José Luis Mosquera
* **Foco:** seguimiento de las acciones del Sprint 2, coherencia entre el tablero y la evidencia técnica, y cierre del flujo Scrumban del proyecto.

---

## 1. Seguimiento de las Acciones del Sprint 2

| ID Acción | Acción comprometida | Responsable | Resultado en el Sprint 3 | Estado |
| :---: | :--- | :--- | :--- | :---: |
| **ACC-04** | Revisar CARP, repetir `FO-10` con marcas de tiempo y verificar por separado XMLRPC y pfsync. | Ricardo Cuero / José Luis Mosquera | El 14-dic se probaron la conmutación y la reversión de las cinco VIP (`PT-06`, `PT-11` y `PT-12`). pfsync quedó demostrado con una conexión TCP/NFS que sobrevivió a la conmutación (`PT-07` y `PT-08`). La memoria no registra una nueva medición de pérdida de paquetes ni del RTO de CARP, y XMLRPC sigue bloqueado. | **Parcial** |
| **ACC-05** | Completar la regla SSH por el puerto `2226` hacia la VLAN 40, demostrar la VPN con MFA, completar los registros DNS internos y probar la continuidad de Kea DHCP. | Ricardo Cuero | La continuidad de Kea DHCP quedó demostrada el 14-dic (`PT-09`). La VPN tiene evidencia TOTP histórica del 9-dic y una sesión activa del 18-dic que no muestra el segundo factor (`PT-34`, PARCIAL). Los registros DNS documentados incluyen `srv1` y `srv2`, pero no `web1`, TrueNAS (`cid-nas`) ni `CID-MGMT`. La regla SSH por el puerto `2226` hacia la VLAN 40 no aparece en la memoria. | **Parcial** |
| **ACC-06** | Completar el cifrado interno, validar rsyslog y chrony, demostrar las alertas de AIDE y Nagios, y medir el RTO/RPO de los respaldos. | Marilin Montes | rsyslog con seis orígenes y NTP verificados (`PT-29` y `PT-30`); AIDE operativo, con su alerta investigada y cerrada (`PT-27`); notificación de Nagios con `status=sent`. El cifrado sigue siendo selectivo (`C2` parcial) y los RTO/RPO de MySQL no están verificados. La restauración ZFS midió un RTO técnico de 72 s y un RPO de 1162 s. | **Parcial** |
| **ACC-07** | Depurar el tablero, ejecutar las pruebas pendientes y consolidar la trazabilidad y las evidencias para la sustentación. | José Luis Mosquera | Las 35 fichas de prueba tienen evidencia identificada. La memoria declara las brechas como limitaciones y riesgos residuales (§1.6 y §13.7) e incluye la guía de sustentación y la lista de verificación de entrega. La depuración del tablero quedó incompleta: `HU-20`, `HU-23` y `HU-24` siguen abiertas en el hito. | **Cumplida con observaciones** |

### Reglas de seguimiento acordadas para el Sprint 3

| Regla | Resultado |
| :--- | :--- |
| **Trazabilidad en el tablero** | No se aplicó: el tablero solo contiene historias de usuario y no registra subtareas para `ACC-04` a `ACC-07`. |
| **Gestión temprana de bloqueos** | `HU-18` mantuvo en su descripción la nota «Estado real: Bloqueado» mientras figuraba `En curso`. El tablero no tiene columna `Bloqueado`. |
| **Historial íntegro de re-pruebas** | La memoria conserva la campaña del 11-dic como antecedente. Las mediciones fuera de umbral (`FO-04` y `FO-10`) constan en los documentos del Sprint 2, pero no se repitieron con una nueva medición de pérdida. |
| **Criterio estricto de cierre** | No se cumplió en todos los casos. Se cerraron historias con tareas sin marcar (`HU-09`, `HU-10`, `HU-15`, `HU-19` y `HU-22`) o con criterios que la memoria mantiene abiertos (`HU-02`, `HU-12` y `HU-21`). |

---

## 2. Análisis del Equipo

| Dimensión | Hallazgo del equipo |
| :--- | :--- |
| **Práctica a mantener** | **Rigor probatorio en la validación.** Las 35 fichas de prueba registran el resultado esperado, el obtenido y una evidencia fechada, con veredictos que distinguen OK, OK con salvedad y PARCIAL. Ningún control se elevó sin evidencia: `C2` y `C3` siguen parciales. Las capturas del 18 y 19-dic se incorporaron con su lectura: qué confirman y qué no alcanzan a demostrar. |
| **Práctica a mantener** | **Pruebas de resiliencia separadas por mecanismo.** El 14-dic se probaron por separado CARP, pfsync, la continuidad TCP/NFS, Kea DHCP y DNS, cada uno con su ficha y con reversión verificada a la condición inicial (`PT-12`). |
| **Práctica a mantener** | **Protección de secretos.** Se publicaron 31 archivos de configuración sanitizados, la memoria no contiene contraseñas ni claves y la dirección de correo de la fig. 30 se enmascaró. |
| **Dificultad a corregir** | **Tablero desfasado de la ejecución.** La evidencia de las pruebas está fechada entre el 9 y el 15-dic, pero el tablero registró 15 de sus 21 cierres el 19-dic. Entre el 11 y el 15-dic hubo al menos 13 historias `En curso` a la vez, frente a un límite de tres. QA y `Completado` ocurrieron el mismo día, y `HU-14` terminó sin responsable asignado. |
| **Dificultad a corregir** | **Cierres sin conciliar con la evidencia.** Se cerraron historias con tareas sin marcar o con criterios que la memoria declara pendientes, en contra de la regla de cierre acordada en el Sprint 2. El 16-dic, `HU-02` cambió a un título (copia externa/offline y restauración completa de BD) que la memoria no demuestra, y se cerró el 19-dic. |
| **Dificultad a corregir** | **Historias granulares sin cierre formal.** `HU-18` a `HU-24` repetían el alcance de las historias principales. El 16-dic se retiraron del tablero sin cerrarse ni vincularse a su historia principal. Después, dos se reincorporaron y cerraron, `HU-19` pasó al hito del Sprint 1 y tres siguen abiertas. |
| **Dificultad a corregir** | **Evidencia gráfica al final.** Las 23 capturas se tomaron el 18 y 19-dic, después del corte del 15-dic, y la sección 1.6 de la memoria aún afirma que no existen capturas reales. |
| **Dificultad a corregir** | **Actividad documental concentrada al final.** El control de versiones no registra cambios entre el 6 y el 14-dic, periodo en el que se fecha la mayor parte de la evidencia. Entre el 15 y el 19-dic se registraron 41 cambios, 24 de ellos el 19-dic. |
| **Dificultad a corregir** | **Numeraciones paralelas.** Las pruebas de los documentos del Sprint 2 (`FO-xx`) y las fichas de la memoria (`PT-xx`) usan identificadores distintos. Además, la matriz de riesgos del proyecto (`R-01` a `R-10`) no coincide con la tabla de riesgos residuales de la memoria (`R-01` a `R-22`). |
| **Riesgo residual al cierre** | Un solo hipervisor; VPN/MFA solo en FW1; XMLRPC bloqueado; sin copia remota ni offline; RTO/RPO de MySQL sin verificar; cifrado selectivo; AIDE y auditd solo en `CID-MGMT`; TrueNAS fuera del colector. La memoria los declara como limitaciones (§13.7.3) y como trabajo pendiente (§16.4.1). |

---

## 3. Lecciones Aprendidas

1. **El tablero se mueve con la evidencia, no con la fecha del hito.** La retrospectiva del Sprint 2 ya lo había señalado: cerrar al vencimiento deja historias en `Completado` con criterios abiertos.
2. **Una historia duplicada se cierra o se fusiona; no basta con retirarla.** Retirarla del tablero la deja abierta en el hito y distorsiona el avance.
3. **El límite WIP solo sirve si el tablero refleja el trabajo real.** Con trece historias `En curso` a la vez, el tablero dejó de mostrar qué se estaba haciendo y quién lo hacía.
4. **Cerrar una historia no cambia el estado de su control.** `HU-09` y `HU-10` se cerraron, pero `C3` y `C2` siguen parciales. La sustentación debe presentar el estado que registra la memoria.
5. **Cada evidencia nueva obliga a revisar todo el documento.** Al incorporar capturas después del corte, hay que actualizar las secciones que las contradicen.
6. **Un solo sistema de identificadores.** Las pruebas y los riesgos deben conservar el mismo identificador en todos los documentos del proyecto.

---

## 4. Acciones de Cierre del Proyecto

| ID Acción | Acción de mejora concreta | Historias | Responsable propuesto (según rol) | Momento | Criterio de verificación |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **ACC-08** | Conciliar el tablero con la memoria técnica: anotar en cada historia cerrada con diferencias la limitación o la tarea pendiente que corresponda, o reabrirla, y cerrar `HU-20`, `HU-23` y `HU-24` con enlace a su evidencia (`PT-09`, `PT-24`, `PT-29` y `PT-30`) o con la limitación declarada. | `HU-02`, `HU-09`, `HU-10`, `HU-12`, `HU-15`, `HU-20` a `HU-24` | Marilin Montes (Facilitadora Ágil) | Antes de cerrar el hito | Hito cerrado y estado de cada historia coincidente con la memoria técnica. |
| **ACC-09** | Revisar en la memoria los puntos señalados por las capturas: servicios en WARNING y CRITICAL de Nagios, disco de repuesto de TrueNAS, etiqueta de la regla «FW1-8444» y afirmación de la sección 1.6 sobre las capturas. | `HU-13`, `HU-15`, `HU-23` | José Luis Mosquera (Líder Técnico / QA) | Siguiente revisión de la memoria | Cada punto corregido o registrado como limitación en la memoria. |
| **ACC-10** | Presentar la sustentación con el estado de la memoria: matriz de once controles, métricas verificadas y limitaciones declaradas (§16.4.4), sin presentar como cerradas las brechas que la memoria mantiene abiertas. | `HU-15` | Ricardo Cuero (PO) | Sustentación | Presentación coherente con la matriz `C1`–`C11` y con las limitaciones de la §1.6. |

---

## 5. Riesgos Residuales que se Entregan con el Proyecto

La memoria técnica (§16.4.1) deja las siguientes acciones para el propietario del laboratorio:

* Completar la copia externa y offline de los respaldos y probar su restauración.
* Mantener documentado el *drill* de promoción de MySQL y conservar la evidencia de RTO/RPO.
* Formalizar la excepción de administración desde la WAN del laboratorio, completar la auditoría global de exclusividad e implementar MFA para SSH/GUI, o declarar su ausencia como aceptada.
* Rotar las contraseñas compartidas y adoptar un gestor de secretos.
* Custodiar las claves de cifrado fuera del host y documentar su procedimiento de recuperación.
* Completar la sincronización XMLRPC por bloques, excluyendo el NAT para no romper la administración de FW2.

---

## 6. Resultado de la Retrospectiva

El Sprint 3 cumplió su parte técnica: la validación quedó respaldada por 35 fichas de prueba sin fallos y la memoria técnica se publicó con evidencia gráfica real. La debilidad volvió a estar en la gestión: el trabajo se registró en el tablero al final y en bloque, y varias historias se cerraron sin que la evidencia respaldara todos sus criterios.

Las acciones `ACC-08` a `ACC-10` buscan que el proyecto cierre con un solo estado, el de la memoria técnica, reflejado también en el tablero y en la sustentación.
