# Sprint 3 — Revisión del Sprint (Sprint Review)

* **Iteración:** Sprint 3 — Validación
* **Corte de la revisión:** 19 de diciembre de 2026 (fecha límite del hito)
* **Equipo:** Ricardo Cuero, Marilin Montes y José Luis Mosquera
* **Fuentes:** estado del tablero y de las listas de tareas al 19-dic-2026; memoria técnica v3.0 (corte técnico al 15-dic-2026, con 23 capturas reales del 18 y 19-dic incorporadas en la sección 15.8)

---

## 1. Estado de las Historias del Hito

Al cierre, el hito agrupa **8 historias: 5 cerradas y 3 abiertas (62,5 %)**. La columna *Contraste* compara el estado del tablero con lo que respalda la memoria técnica.

| ID | Historia | Tareas marcadas | Estado en el tablero | Evidencia en la memoria técnica v3.0 | Contraste |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **HU-14** | Validar los controles de seguridad mediante pruebas y evidencias | 14 / 14 | Cerrada el 19-dic. En curso desde el 11-dic; QA y Completado el 19-dic. Sin responsable asignado. | 35 fichas de prueba (`PT-01` a `PT-35`) con evidencia fechada; matriz `C1`–`C11` con 9 controles confirmados y 2 parciales (cap. 12 y 14). | **Coincide.** |
| **HU-15** | Documentar los resultados y preparar la sustentación del proyecto | 12 / 13 | Cerrada el 19-dic. En curso desde el 11-dic; pasó a Completado sin pasar por QA. | Memoria v3.0 publicada el 19-dic como documento final en PDF; 23 capturas reales (§15.8); guía de sustentación y lista de verificación de entrega (Anexo G); documentación de arquitectura y diagramas de red (17 y 19-dic). | **Diferencia:** la tarea «Elaborar el informe final» quedó sin marcar, aunque el informe se publicó. |
| **HU-18** | Acceso administrativo | 8 / 8 | Cerrada el 19-dic. | Reglas de administración desde VLAN 40 hacia FW1 y FW2 por HTTPS y SSH; HTTP/2 200 desde `CID-MGMT` y cuatro *timeouts* desde VLAN 10 (`PT-04` y `PT-35`, OK con salvedad). La VLAN 40 solo es alcanzable con el túnel VPN (figs. 20 a 23). | **Coincide, con una nota sin actualizar:** la descripción conserva «Estado real: Bloqueado; la regla de reenvío SSH hacia MGMT por el puerto 2226 está pendiente», y la memoria no registra esa regla. |
| **HU-20** | Configuración del servicio DHCP | 1 / 8 | Abierta. Retirada del tablero el 16-dic. | Kea DHCP HA demostrado el 14-dic: con DHCPv4 detenido en FW1, FW2 pasó a *partner-down* y un cliente completó DORA (`10.0.20.28/24`); después la relación volvió a HOT-STANDBY (`PT-09`, OK). | **Sin actualizar:** la memoria respalda la redundancia que pedía la historia, pero la historia sigue abierta. |
| **HU-21** | Configuración del servicio DNS interno | 8 / 8 | Cerrada el 19-dic. Retirada del tablero el 16-dic y reincorporada el 19-dic. | BIND primario (SRV1) y secundario (SRV2) con seriales coincidentes, AXFR sin llave rechazado y recursión cerrada (`PT-13`); resolución de `portal.cid.internal` desde VLAN 10 (`PT-03`); respuesta de SRV2 con BIND detenido en SRV1 el 14-dic (`PT-10`, RTO no medido). | **Diferencia:** la memoria documenta cinco registros A (`srv1`, `srv2`, `mail`, `mail2` y `portal`) y declara que TrueNAS y `CID-MGMT` no tienen registro A aprobado. La lista marca como verificadas las resoluciones de `web1` y `cid-nas`. |
| **HU-22** | Sincronización de configuración y estados entre firewalls | 6 / 7 | Cerrada el 19-dic. Retirada del tablero el 16-dic y reincorporada el 19-dic. | pfsync con `syncok 1` y una conexión TCP/NFS que sobrevivió a la conmutación del 14-dic (`PT-07` y `PT-08`, OK). | **Diferencia:** XMLRPC sigue bloqueado para preservar el NAT de FW2 (§8.5) y la tarea «Revisar la configuración XMLRPC» quedó sin marcar. Está demostrada la transferencia de estados, no la de configuración. |
| **HU-23** | Protección del almacenamiento mediante RAIDZ2 | 0 / 6 | Abierta. Retirada del tablero el 16-dic. | `pool-cid` ONLINE con `raidz2-0` de cuatro discos sin errores y *scrub* del 9-dic con 0 B reparados (`PT-24` y fig. 32). SMART no aplica en discos virtuales. | **Sin actualizar.** Además, la fig. 32 muestra el disco de repuesto como UNAVAIL, mientras que `PT-24` lo registra como AVAIL; la memoria pide revisar la diferencia. |
| **HU-24** | Logs y NTP | 0 / 8 | Abierta. Retirada del tablero el 16-dic. | rsyslog central con seis orígenes y correlación menor a 1 s; cinco nodos Linux con `NTPSynchronized=yes` (`PT-29` y `PT-30`, OK con salvedad); colector con una carpeta por origen (fig. 31). | **Sin actualizar.** TrueNAS no envía sus registros al colector y mantiene la zona horaria `America/Los_Angeles`; el reenvío no usa TLS. |

> *Sobre `HU-19`:* formó parte del hito desde el 6-dic. El 16-dic se reasignó al hito del Sprint 1 y se cerró con 8 de 9 tareas marcadas («Simular la caída de FW1» quedó sin marcar). Su comentario registra la pérdida del **3,33 %** de `FO-10` frente al umbral del **1 %**. La memoria documenta la conmutación y la reversión de las cinco VIP el 14-dic (`PT-06`, `PT-11` y `PT-12`), pero no una nueva medición de pérdida de paquetes.

> *Sobre las historias granulares:* el 16-dic se retiraron del tablero `HU-20` a `HU-24`. `HU-21` y `HU-22` se reincorporaron y cerraron el 19-dic. `HU-20`, `HU-23` y `HU-24` siguen abiertas en el hito y sin responsable, y explican el 62,5 % de avance.

---

## 2. Criterios Trasladados del Sprint 2

| ID | Criterio pendiente al 15-dic | Tareas marcadas | Estado en el tablero | Situación en la memoria técnica v3.0 |
| :---: | :--- | :---: | :--- | :--- |
| **HU-02** | Copia remota y offline (3-2-1-1-0), recuperación integral y verificación periódica de la restauración. | 9 / 9 | Cerrada el 19-dic. El 16-dic cambió su título a «Validar copia de respaldo externa/offline (regla 3-2-1-1-0) y prueba de restauración completa de BD». | La estrategia 3-2-1-1-0 sigue incompleta: no hay réplica remota (`replication.query` vacío) ni copia offline. Los RTO/RPO de MySQL no están verificados y la restauración de MySQL probada es parcial, de una tabla (`PT-18`). Los respaldos cifrados del 13-dic de SRV1 y SRV2 están en TrueNAS (fig. 33); su `SHA-256` y su restauración siguen pendientes de captura. |
| **HU-09** | TOTP reciente, auditoría global de exclusividad, MFA en SSH/GUI y VPN/MFA en FW2. | 9 / 10 | Cerrada el 19-dic. Sin marcar: «Documentar los permisos y resultados de las pruebas». | `C3` sigue **PARCIAL** y `PT-34` también (autenticación TOTP histórica del 9-dic). La fig. 25 muestra una sesión OpenVPN activa el 18-dic (23:00, AES-256-GCM), pero no el paso del segundo factor. La auditoría global y el MFA en SSH/GUI siguen pendientes, y la VPN/MFA solo opera en FW1. |
| **HU-10** | Cifrado de NFS, rsyslog, discos y datasets; distribución de la CA. | 9 / 10 | Cerrada el 19-dic. Sin marcar: «Verificar la validez de los certificados». | `C2` sigue **PARCIAL**: NFS con `sec=sys`, rsyslog sin TLS, discos sin LUKS y datasets `web` y `svc` sin cifrar. La CA interna no está distribuida a todos los clientes y conviven certificados autofirmados (`PT-22`, OK con salvedad). |
| **HU-12** | Vinculación de cambios, exclusión de secretos y recuperación de una versión anterior. | 11 / 11 | Cerrada el 19-dic. | La memoria (corte del 15-dic) clasifica el versionamiento de configuraciones como PARCIAL y no registra la recuperación de una versión anterior. Después del corte, el 16-dic se creó la estructura de configuraciones por equipo y el 19-dic se versionaron 31 archivos de configuración sanitizados de pfSense, `CID-MGMT`, SRV1/SRV2, TrueNAS, WEB1 y WEB2. |

Las historias aceptadas en la revisión del Sprint 2 se cerraron en el tablero el 18-dic (`HU-01`) y el 19-dic (`HU-03`, `HU-04`, `HU-11` y `HU-13`); sus observaciones operativas se mantienen en la memoria. `HU-16` y `HU-17`, del Sprint 1, se cerraron el 19-dic, después de que el 16-dic se actualizaran la matriz de riesgos, la matriz de amenazas y vulnerabilidades y el inventario de activos.

---

## 3. Resultados de la Validación (`HU-14`)

### 3.1 Fichas de prueba vigentes

| Veredicto | Cantidad | Pruebas |
| :--- | :---: | :--- |
| **OK** | 14 | `PT-01`, `PT-02`, `PT-03`, `PT-06`, `PT-07`, `PT-08`, `PT-09`, `PT-11`, `PT-12`, `PT-14`, `PT-16`, `PT-20`, `PT-21`, `PT-32` |
| **OK con salvedad** | 20 | `PT-04`, `PT-05`, `PT-10`, `PT-13`, `PT-15`, `PT-17`–`PT-19`, `PT-22`–`PT-31`, `PT-33`, `PT-35` |
| **PARCIAL** | 1 | `PT-34` (evidencia TOTP histórica; inicio de sesión reciente pendiente) |
| **Fallida** | 0 | — |
| **Total** | **35** | — |

### 3.2 Fechas de la evidencia

| Fecha | Fichas | Ámbito |
| :---: | :--- | :--- |
| **4-dic** (antecedente) | `PT-19` | Promoción histórica de MySQL. |
| **9-dic** | `PT-24`, `PT-34` | Pool ZFS y *scrub*; autenticación OpenVPN + TOTP. |
| **11-dic** | `PT-05`, `PT-20`–`PT-23`, `PT-33` | Matriz de flujos; portal en alta disponibilidad, TLS y NFS; Suricata. |
| **13-dic** | `PT-01`–`PT-03`, `PT-13`–`PT-18`, `PT-25`, `PT-26`, `PT-31`, `PT-32` | Segmentación desde VLAN 10; zonas DNS; MySQL (réplica, checksum, TLS, respaldo y restauración); snapshots y restauración ZFS; Nagios (actualizado el 14-dic); AdGuard. |
| **14-dic** | `PT-06`–`PT-12`, `PT-27`–`PT-30` | Conmutación del perímetro (CARP, pfsync, TCP/NFS, Kea DHCP y DNS); AIDE, auditd, rsyslog y NTP. |
| **15-dic** | `PT-04`, `PT-35` | Administración desde VLAN 40. |

34 de las 35 fichas tienen evidencia fechada entre el 9 y el 15-dic. La prueba integral del perímetro se concentró en la ventana del 14-dic, con reversión completa a la condición inicial (`PT-12`).

### 3.3 Evolución de la evidencia

| Registro | Fecha | Contenido |
| :--- | :---: | :--- |
| **Campaña integral de pruebas** | 11-dic | 58 pruebas: 39 OK, 9 PARCIAL, 0 FALLIDO, 6 PENDIENTE, 3 NO IMPLEMENTADO y 1 NO APLICA. Se conserva como antecedente, porque varias de sus pruebas pendientes o parciales se resolvieron después. |
| **Memoria v0.9** | 11-dic | Documentación del corte oficial, usada como base de contraste. |
| **Memoria v1.0** | 13-dic | Informe de auditoría con las matrices CID y el cierre de los controles 1 a 11. |
| **Memoria v2.0** | 14-dic | Memoria técnica integral en un único documento. |
| **Memoria v3.0** | 15-dic | Estructura de 16 capítulos y anexos; actualización de los controles 3, 9, 10 y 11. |
| **Capturas reales** | 18 y 19-dic | 23 capturas incorporadas en la sección 15.8, sin cambiar el estado de ningún control. |
| **Publicación** | 19-dic | Memoria v3.0 publicada como documento final en PDF. |

### 3.4 Observaciones de las capturas del 18 y 19-dic

* **Nagios (18-dic, 21:19):** los 8 hosts están UP. De 39 servicios, 30 están OK, 2 en WARNING, 1 en UNKNOWN y 6 en CRITICAL. Al corte del 15-dic constaban dos alertas abiertas en WEB2; la memoria indica revisar los servicios en WARNING y CRITICAL antes de la entrega.
* **Notificaciones:** Postfix envía las alertas por TLS con `status=sent`; la recepción en el buzón sigue sin captura.
* **OpenVPN:** sin túnel, la VLAN 40 no responde; con túnel se alcanzan Nagios y la GUI de FW1. Una regla etiquetada «FW1-8444» apunta a FW2 y su etiqueta debe corregirse.
* **TrueNAS:** el disco de repuesto aparece UNAVAIL. La interfaz web no es accesible desde el navegador y el equipo se administra desde la consola.
* **Coherencia del documento:** la sección 1.6 todavía afirma que no existen capturas de pantalla reales, lo que ya no coincide con la sección 15.8.

---

## 4. Indicadores de Seguimiento del Sprint 3

| Indicador | Fórmula / Fuente | Resultado Sprint 3 | Interpretación |
| :--- | :--- | :---: | :--- |
| **Cierre del hito** | $\text{Historias cerradas} / \text{historias del hito} \times 100$ | `5 / 8 × 100 = 62,5 %` | Las tres historias abiertas (`HU-20`, `HU-23` y `HU-24`) están fuera del tablero desde el 16-dic. |
| **Avance de las listas de tareas** | $\text{Tareas marcadas} / \text{tareas del hito} \times 100$ | `49 / 72 × 100 = 68,1 %` | Listas completas: `HU-14`, `HU-18` y `HU-21`. Sin tareas marcadas: `HU-23` y `HU-24`. |
| **Cierres con lista incompleta** | Historias cerradas con tareas sin marcar | `5` | `HU-09`, `HU-10`, `HU-15`, `HU-22` y `HU-19` (cerrada al pasar al hito del Sprint 1). La política de `Hecho` exige la lista completa. |
| **Criterios trasladados** | Historias trasladadas cerradas en el tablero | `4 / 4` | La memoria mantiene como parciales `C2` (`HU-10`) y `C3` (`HU-09`). También declara como limitaciones la copia externa/offline (`HU-02`) y el versionado de configuraciones (`HU-12`, al corte del 15-dic). |
| **Concentración de cierres** | Elementos del tablero completados por fecha (gráfico *burn-up*) | `15 de 21` el 19-dic | Completados acumulados: 4 hasta el 15-dic, 5 el 16-dic, 6 el 18-dic y 21 el 19-dic. |
| **Trabajo en curso simultáneo** | Historias en `En curso` a la vez entre el 11 y el 15-dic | Al menos `13` | El límite es de una historia por integrante (tres en total). |
| **Paso por QA** | Historias del Sprint con estado QA antes de `Completado` | `8 de 9` | En todas, QA y `Completado` ocurrieron el mismo día (19-dic). `HU-15` pasó directamente a `Completado`. |
| **Tiempo de ciclo** | Días desde `En curso` hasta `Completado` | `8` a `14` días | 8 días en `HU-14` y `HU-15`; 14 días en `HU-02`, `HU-09`, `HU-10`, `HU-12` y `HU-18`, y también en `HU-21` y `HU-22`, que estuvieron fuera del tablero del 16 al 19-dic. Todas las historias del hito se completaron el 19-dic. |
| **Historias sin responsable** | Historias del hito sin asignación al cierre | `4 / 8` | `HU-14`, `HU-20`, `HU-23` y `HU-24`. Las asignaciones de `HU-15`, `HU-18`, `HU-21` y `HU-22` se registraron el 19-dic. |
| **Controles CID confirmados** | Matriz `C1`–`C11` (memoria v3.0, cap. 14) | `9 / 11` | `C2` y `C3` siguen parciales; las capturas posteriores no cambiaron el estado de ningún control. |
| **Pruebas sin fallo** | Fichas `PT-01` a `PT-35` | `34 / 35`; `0` fallidas | `PT-34` sigue parcial. |
| **Evidencia gráfica** | Capturas reales incorporadas | `23` | Tomadas el 18 y 19-dic; el resto del catálogo conserva marcadores de captura pendiente. |

> *Nota: el tablero no registra estimaciones, por lo que los indicadores se expresan en historias y tareas. El paso por QA y el tiempo de ciclo se calcularon sobre las nueve historias del alcance del Sprint: `HU-02`, `HU-09`, `HU-10`, `HU-12`, `HU-14`, `HU-15`, `HU-18`, `HU-21` y `HU-22`.*

---

## 5. Cobertura de la Tríada CID al Cierre del Proyecto

| Pilar | Estado (memoria v3.0) | Mayor fortaleza | Mayor brecha declarada |
| :--- | :---: | :--- | :--- |
| **Confidencialidad** | PARCIAL | Segmentación probada y TLS en los canales críticos. | Auditoría global de exclusividad administrativa pendiente y cifrado no integral. |
| **Integridad** | CONFIRMADA, con límites de cobertura | Checksums, AIDE y restauración verificada con `SHA-256`. | AIDE solo en `CID-MGMT` y registros sin firma. |
| **Disponibilidad** | PARCIAL | Alta disponibilidad web medida; perímetro y DNS demostrados; monitoreo operativo. | RTO/RPO de MySQL sin verificar, un solo hipervisor y copia externa/offline pendiente. |

La memoria concluye que la tríada no está cubierta de manera homogénea. Demuestra la integridad de los datos y la alta disponibilidad web, del perímetro y de DNS. La confidencialidad y la disponibilidad global siguen parciales.

---

## 6. Seguimiento de Riesgos (Matriz del Proyecto)

| Riesgo | Estado en la matriz | Situación al cierre del Sprint 3 | Evidencia |
| :---: | :---: | :--- | :--- |
| **R-01** | En tratamiento | La política *Default-Deny* bloquea VLAN 10 → MySQL y los flujos autorizados funcionan. | `PT-01`–`PT-05` |
| **R-02** | En tratamiento | OpenVPN opera solo en FW1. Hay una sesión activa capturada el 18-dic, pero el inicio de sesión TOTP reciente sigue pendiente. | `PT-34`, fig. 25 |
| **R-03** | En tratamiento | La administración está restringida a VLAN 40; la auditoría global y el MFA en SSH/GUI siguen pendientes. | `PT-04`, `PT-35` |
| **R-04** | En tratamiento | La conmutación del portal está demostrada. El portal depende del NFS de TrueNAS y Nagios mostraba 6 servicios en CRITICAL el 18-dic. | `PT-20`–`PT-23`, figs. 27 a 29 |
| **R-05** | En tratamiento | RAIDZ2 en línea y restauración verificada; sin copia remota ni offline, y con el estado del disco de repuesto por revisar. | `PT-24`–`PT-26`, fig. 32 |
| **R-06** | En tratamiento | Registros centralizados de seis orígenes y hora sincronizada; AIDE y auditd solo en `CID-MGMT` y TrueNAS fuera del colector. | `PT-27`–`PT-30`, fig. 31 |
| **R-07** | Mitigado | El direccionamiento `10.0.X.0/24` se aplicó en todas las VLAN. | Memoria v3.0, cap. 6 |
| **R-08** | En tratamiento | Un solo hipervisor concentra el laboratorio; la memoria lo declara como su limitación más importante. | Memoria v3.0, §13.7.3 |
| **R-09** | En tratamiento | Se observó su disparador: historias sin responsable (`HU-14`, `HU-20`, `HU-23` y `HU-24`) y una nota de bloqueo sin seguimiento en `HU-18`. | Tablero al 19-dic |
| **R-10** | Mitigado | Las configuraciones se publicaron sanitizadas, la memoria no contiene secretos y el correo de la fig. 30 está enmascarado. | Memoria v3.0, §15.8 |

> *La memoria técnica mantiene un registro propio de 22 riesgos residuales (tabla 140) con otra numeración. Por ejemplo, su `R-01` corresponde a la pérdida del hipervisor único.*

---

## 7. Resultado de la Revisión

El Sprint 3 cumplió su objetivo técnico. La validación (`HU-14`) quedó documentada con 35 fichas de prueba sin fallos y 9 de 11 controles confirmados, y la documentación final (`HU-15`) se publicó el 19-dic con 23 capturas reales.

En el tablero se cerraron 5 de las 8 historias del hito y las 4 historias trasladadas del Sprint 2. El contraste con la memoria técnica muestra tres situaciones:

* **Coinciden:** `HU-14` y `HU-18` (esta última con una nota de bloqueo sin actualizar).
* **Con diferencias:** `HU-15`, `HU-21`, `HU-22` y las cuatro historias trasladadas (`HU-02`, `HU-09`, `HU-10` y `HU-12`). Se cerraron con tareas sin marcar o con criterios que la memoria mantiene como limitación.
* **Sin actualizar:** `HU-20`, `HU-23` y `HU-24` siguen abiertas, aunque la memoria registra evidencia de buena parte de su alcance.

El cierre en el tablero no cambia el estado de los controles: `C2` y `C3` continúan parciales.

---

## 8. Pendientes de Cierre

Del contraste anterior se derivan los siguientes pendientes:

* Conciliar el tablero con la memoria técnica: registrar en cada historia cerrada con diferencias la limitación que corresponda, o reabrirla, y cerrar o vincular `HU-20`, `HU-23` y `HU-24` a la evidencia existente (`PT-09`, `PT-24`, `PT-29` y `PT-30`).
* Revisar los puntos que señalan las capturas: servicios en WARNING y CRITICAL de Nagios, estado del disco de repuesto, etiqueta de la regla «FW1-8444» y la afirmación de la sección 1.6 sobre las capturas.
* Presentar en la sustentación la matriz de once controles, las métricas verificadas y las limitaciones declaradas, como recomienda la sección 16.4.4 de la memoria.
* Dejar registradas como trabajo pendiente del laboratorio las acciones de la sección 16.4.1: copia externa y offline, MFA para SSH/GUI, sincronización XMLRPC por bloques y rotación de las contraseñas compartidas.

---

## 9. Conclusión

El Sprint 3 cerró la validación técnica y la documentación final del proyecto: **35 fichas de prueba sin fallos**, **9 de 11 controles CID confirmados** y la memoria técnica publicada con evidencia gráfica real. En la gestión, el tablero concentró los cierres en la fecha del hito y cerró historias con criterios que la memoria mantiene abiertos. Conciliar ambos registros es el último paso para que el proyecto tenga un único estado verificable.
