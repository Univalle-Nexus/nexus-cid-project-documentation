# Sprint 2 — Revisión del Sprint (Sprint Review)

**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Iteración:** Sprint 2 — Ejecución e Infraestructura Base  
**Fecha:** 05 de diciembre de 2026  
**Participantes:** Ricardo Cuero , Marilin Montes , José Luis Mosquera .  
**Objetivo de la revisión:** Presentar los avances de implementación de la infraestructura de red, los controles de seguridad y los mecanismos de continuidad; verificar los resultados obtenidos frente a los criterios de aceptación y establecer los elementos que requieren continuidad.

## 1. Resumen de resultados del Sprint

Durante el Sprint 2 se avanzó en la configuración de la infraestructura de red y en la implementación de controles relacionados con la tríada CID: Confidencialidad, Integridad y Disponibilidad.

Se realizaron configuraciones de segmentación mediante VLAN, servicios DHCP, mecanismos de alta disponibilidad del gateway, sincronización de configuración entre firewalls y recuperación de respaldos en máquinas virtuales clonadas.

Sin embargo, las pruebas también identificaron resultados parciales y controles pendientes. En particular, las pruebas de conmutación CARP no alcanzaron el umbral de pérdida de paquetes definido en DEC-H03, y quedaron pendientes validaciones de DNS, acceso administrativo, VPN, FIM, centralización de registros y monitoreo.

Por esta razón, la revisión diferencia entre actividades configuradas, resultados demostrados y criterios que todavía no se han validado.

## 2. Estado de las historias de usuario

| Historia de usuario | Responsable registrado | Estado de revisión | Resultado y observaciones |
|---|---|---|---|
| **HU-01 — Segmentación de la red corporativa** | Ricardo Cuero | En revisión / QA | Se configuraron las VLAN 10, 20, 30 y 40. Se avanzó en la distribución de servicios y reglas de comunicación. La prueba negativa de acceso de usuarios a la base de datos y algunas validaciones de conectividad permanecen pendientes. |
| **HU-02 — Validar la recuperación de respaldos** | Por confirmar | Parcial | FO-12 permitió comprobar la restauración de archivos `config.xml` en máquinas virtuales clonadas. Falta completar la trazabilidad de los respaldos posteriores a los cambios CC-05 y CC-06, además de medir RTO y RPO. |
| **HU-03 — Detectar modificaciones en archivos críticos** | Por confirmar | Pendiente | No se dispone de evidencia suficiente para declarar validada la detección de modificaciones mediante FIM. Se requiere completar la configuración y demostrar la generación de alertas. |
| **HU-04 — Mantener disponible el portal ante la falla de un nodo** | Por confirmar | En configuración / pendiente de validación | Se reportó la configuración del clúster Nginx con Keepalived. No se cuenta con un resultado de prueba de conmutación del portal que permita declarar cumplido su criterio de aceptación. |
| **HU-09 — Proteger accesos administrativos mediante mínimo privilegio** | Ricardo Cuero | Bloqueada / parcial | Se aisló la VLAN 40 y se recuperó el acceso WebGUI mediante CC-03. Continúan pendientes la validación de restricciones administrativas, VPN con MFA y pruebas de acceso permitido y denegado. |
| **HU-10 — Proteger comunicaciones y datos mediante cifrado** | Ricardo Cuero | En progreso | Se definieron las subredes punto a punto `10.255.1.0/30` y `10.255.2.0/30`, además de la arquitectura TLS. Falta demostrar los túneles WireGuard y la protección HTTPS/TLS del portal mediante pruebas. |
| **HU-11 — Garantizar integridad de registros y sincronización horaria** | Marilin Montes | Pendiente | Se diseñó el flujo de registros y sincronización horaria hacia BV-MON01 (`10.0.20.40`). La recepción efectiva de Syslog, la sincronización NTP y la integridad de los registros requieren validación. |
| **HU-12 — Controlar y versionar cambios de configuración de infraestructura** | Marilin Montes | En revisión / QA | Se trabajó con el repositorio Git y el registro de cambios CC-01 a CC-06. La revisión de versiones y la trazabilidad de cambios avanzaron; la recuperación de respaldos se evalúa por separado en HU-02. |
| **HU-13 — Implementar mecanismos de monitoreo y continuidad de servicios críticos** | José Luis Mosquera | En progreso / validación pendiente | Se identificaron los servicios críticos y las necesidades de monitoreo. No se cuenta con evidencia suficiente para declarar validado el monitoreo mediante Zabbix ni la generación de alertas de disponibilidad. |
| **HU-18 — Restringir el acceso administrativo desde la red de gestión** | Por confirmar | Bloqueada | Se identificó como pendiente la regla de acceso SSH por el puerto 2226 desde la VLAN de gestión. Se requiere demostrar el acceso desde un origen autorizado y la denegación desde uno no autorizado. |
| **HU-19 — Alta disponibilidad del gateway mediante CARP** | Por confirmar | Parcial / no cumple umbral | Se ejecutaron pruebas de conmutación y retorno entre BV-FW01 y BV-FW02. Aunque se observó el cambio de estado MASTER/BACKUP, las pruebas FO-04 y FO-10 superaron el máximo de pérdida de paquetes permitido. |
| **HU-20 — Configuración del servicio DHCP** | Por confirmar | Parcial | La prueba FO-08 permitió comprobar la asignación de direcciones IP mediante Kea en las VLAN verificadas. La redundancia DHCP en BV-FW02 no está demostrada. |
| **HU-21 — Configuración del servicio DNS interno** | Por confirmar | Pendiente / parcial | La resolución de los nombres internos `srv1`, `web1` y `cid-nas` continúa pendiente de validación. |
| **HU-22 — Sincronización de configuración y estados entre firewalls** | Por confirmar | Parcial | FO-11 permitió revisar la sincronización de configuración mediante XMLRPC. La transferencia efectiva de estados mediante pfsync continúa en verificación. |
| **HU-23 — Implementar almacenamiento RAIDZ2** | Por confirmar | Configurado / validación pendiente | Se reportó la configuración del almacenamiento TrueNAS con RAIDZ2 y la ejecución de tareas de mantenimiento ZFS. Se debe conservar evidencia específica de la integridad y el estado del almacenamiento para confirmar sus criterios de aceptación. |

**Nota sobre los responsables:** se conservan los responsables que aparecen en el documento de revisión original. En las historias nuevas se indica «Por confirmar» porque no se cuenta con una asignación individual verificada.

## 3. Resultados de las pruebas ejecutadas

Las pruebas siguientes permiten observar el comportamiento de la infraestructura durante el Sprint 2. Se conserva el resultado registrado y se relaciona cada prueba con la historia funcional correspondiente.

| ID de prueba | Historia relacionada | Descripción | Resultado registrado | Evaluación |
|---|---|---|---|---|
| **FO-03** | HU-19 | Deshabilitar la interfaz WAN de BV-FW01 y observar la conmutación CARP. | BV-FW02 asumió el estado MASTER y BV-FW01 recuperó posteriormente su rol. No se registró un RTO exacto. | Parcial: se observó la conmutación, pero falta medir el tiempo de recuperación. |
| **FO-04** | HU-19 | Enviar 60 paquetes durante la conmutación CARP. | Se recibieron 57 de 60 paquetes. Pérdida: 5 %. | No cumple el umbral de pérdida máxima del 1 %. |
| **FO-05** | HU-19 | Deshabilitar OPT2 de BV-FW01, observar la VIP y restaurar la interfaz. | BV-FW02 asumió MASTER y se observó el retorno del firewall principal. | Parcial: falta completar la medición temporal. |
| **FO-08** | HU-01, HU-20 y HU-21 | Comprobar asignación DHCP y resolución DNS en las VLAN. | Kea entregó direcciones IP en las VLAN verificadas. La resolución de nombres internos permaneció pendiente. | Parcial: DHCP fue comprobado; DNS requiere validación independiente. |
| **FO-10** | HU-19 | Ejecutar 60 pings durante la conmutación de OPT2 desde SRV1 hacia `10.0.20.1`. | Se recibieron 58 de 60 paquetes. Pérdida: 3,33 %. RTT promedio: 2,801 ms; máximo: 6,469 ms. | No cumple el umbral de pérdida máxima del 1 %. |
| **FO-11** | HU-22 | Revisar reglas, NAT, sincronización XMLRPC y transferencia de estados pfsync. | Se reportó sincronización de configuración; la transferencia efectiva de estados seguía en verificación. | Parcial: no se demuestra todavía el funcionamiento completo de ambos mecanismos. |
| **FO-12** | HU-02 | Restaurar archivos `config.xml` en máquinas virtuales clonadas. | Se comprobó la restauración funcional en los clones. Quedó pendiente actualizar/exportar respaldos posteriores a CC-05 y CC-06. | Parcial: la restauración fue demostrada, pero falta completar la vigencia y trazabilidad de los respaldos y medir RTO/RPO. |

### Interpretación de los resultados

- **FO-03 y FO-05:** demuestran que se observó el cambio de rol entre firewalls, pero no permiten confirmar el cumplimiento del RTO porque no se registraron tiempos exactos.
- **FO-04 y FO-10:** evidencian que la conmutación todavía no cumple el criterio de pérdida de paquetes establecido en DEC-H03.
- **FO-08:** debe separarse en validaciones de DHCP y DNS para que el resultado de un servicio no se utilice como evidencia del otro.
- **FO-11:** la sincronización XMLRPC no debe confundirse con la transferencia de estados pfsync.
- **FO-12:** demuestra restauración funcional en clones, pero no demuestra por sí sola el cumplimiento de RTO/RPO ni la vigencia de todos los respaldos.

## 4. Indicadores de seguimiento del Sprint

| Indicador | Resultado de la revisión |
|---|---|
| Historias comprometidas en la planificación inicial | 6 historias: HU-01, HU-09, HU-10, HU-11, HU-12 y HU-13. |
| Estimación inicial documentada | 31 puntos de historia, pendiente de reconciliar con la matriz de estimaciones y asignaciones del Excel. |
| Historias adicionales incorporadas al alcance del Sprint 2 | HU-18 a HU-23. |
| Historias con resultados parciales o pendientes | Se identificaron avances parciales y validaciones pendientes en varias historias; no se declara el cierre total del alcance. |
| Pruebas de continuidad del gateway | FO-03, FO-04, FO-05 y FO-10 ejecutadas, con resultados parciales o fuera del umbral. |
| Prueba de recuperación | FO-12 demostró restauración funcional en máquinas virtuales clonadas; RTO/RPO pendientes. |
| Bloqueo técnico identificado | Regla de acceso SSH por el puerto 2226 desde la VLAN de gestión. |
| Pendiente de validación técnica | Parámetros y condiciones de las pruebas de conectividad y continuidad, incluidos los necesarios para completar FO-07. |

## 5. Cobertura de la tríada CID

| Pilar | Avances observados | Validaciones pendientes |
|---|---|---|
| **Confidencialidad (C)** | Segmentación mediante VLAN y aislamiento de la red de gestión. | Pruebas negativas de acceso a la base de datos, reglas administrativas, VPN con MFA y cifrado de comunicaciones. |
| **Integridad (I)** | Registro de cambios en Git, revisión de sincronización XMLRPC y restauración funcional de configuraciones. | Detección FIM, integridad de registros, transferencia efectiva de estados pfsync y trazabilidad completa de respaldos. |
| **Disponibilidad (D)** | Conmutación CARP observada, configuración del clúster web y asignación DHCP en las VLAN verificadas. | Cumplimiento del umbral CARP, medición del RTO, failover del portal, redundancia DHCP y monitoreo de servicios críticos. |

## 6. Acuerdos y pendientes para continuar

Como resultado de la revisión, se identifican los siguientes elementos que deben continuar en el Sprint 3:

1. Corregir el comportamiento de CARP y repetir las pruebas de pérdida de paquetes y RTO.
2. Completar la regla SSH de administración desde la VLAN de gestión y las pruebas de acceso permitido y denegado.
3. Completar las validaciones de VPN con MFA y cifrado de comunicaciones.
4. Finalizar la configuración y las pruebas de resolución DNS interna y redundancia DHCP.
5. Demostrar la recepción de registros, sincronización NTP y detección de cambios mediante FIM.
6. Completar la verificación de XMLRPC y pfsync por separado.
7. Completar las pruebas de recuperación de respaldos y documentar los valores de RTO/RPO.
8. Ejecutar las pruebas de monitoreo y continuidad de los servicios críticos.
9. Consolidar las evidencias y resultados de las historias para la validación general del proyecto mediante HU-14 y la documentación final mediante HU-15.

## 7. Conclusión de la revisión

El Sprint 2 permitió avanzar en la construcción de la infraestructura base de NEXUS y obtener resultados técnicos iniciales sobre segmentación, DHCP, conmutación del gateway, sincronización de configuración y recuperación de respaldos.

La revisión también evidenció que varios mecanismos requieren completar sus pruebas antes de considerarse aceptados. En particular, la disponibilidad del gateway no alcanza todavía el umbral definido, y continúan pendientes controles de seguridad, integridad y continuidad.

Por tanto, el resultado del Sprint 2 se considera un avance parcial de la infraestructura y sus controles. Los pendientes identificados deberán mantenerse visibles en el backlog, con sus respectivas historias, responsables, pruebas y evidencias, para dar continuidad al trabajo durante el Sprint 3.
