# Sprint 2 — Planeación (Sprint Planning)

* **Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID
* **Iteración:** Sprint 2 — Ejecución e Infraestructura Base
* **Marco de trabajo:** Scrumban
* **Equipo:** Ricardo Cuero , Marilin Montes , José Luis Mosquera

---

## 1. Objetivo del Sprint

Avanzar en la implementación y validación de la infraestructura de red y los controles de seguridad de NEXUS, tomando como base la arquitectura definida durante el Sprint 1.

El trabajo contempla la segmentación de la red corporativa mediante `VLAN 10`, `20`, `30` y `40`, el establecimiento de reglas de comunicación y acceso, la alta disponibilidad de los firewalls mediante CARP y los mecanismos de sincronización `pfsync`/`XMLRPC`.

También comprende la configuración y validación de servicios de infraestructura como DHCP, DNS interno, almacenamiento TrueNAS con RAIDZ2, disponibilidad del portal web mediante Nginx y Keepalived, acceso administrativo, cifrado de comunicaciones, monitoreo, registros centralizados y control de cambios de configuración.

El Sprint busca dejar evidencia verificable del comportamiento de los controles implementados, identificando las configuraciones realizadas, las pruebas ejecutadas, los resultados obtenidos y los aspectos que requieren corrección o validación posterior.

---

## 2. Capacidad del Equipo y Políticas WIP

| Integrante | Rol Scrumban | Enfoque de trabajo | Límite WIP |
| :--- | :--- | :--- | :---: |
| **Ricardo Cuero** | Responsable de Producto | Coordinación de prioridades y actividades de infraestructura y seguridad | Máx. 1 tarea |
| **Marilin Montes** | Facilitador Ágil | Seguimiento del tablero, documentación, integridad y trazabilidad | Máx. 1 tarea |
| **José Luis Mosquera** | Líder Técnico  | Coordinación técnica, pruebas y verificación de controles | Máx. 1 tarea |
| **Total** | — | — | **Máx. 3 tareas en curso** |

> **Nota sobre la capacidad:** La planificación inicial registraba una distribución de 31 puntos entre los tres integrantes. Sin embargo, el archivo de matrices del proyecto mantiene las estimaciones del backlog como pendientes de asignación. Por tanto, los 31 puntos no se presentan aquí como una capacidad validada hasta contrastarlos con las estimaciones y el tablero del equipo.

---

## 3. Historias de Usuario del Sprint 2

El milestone `Sprint 2 - Ejecución` contiene las siguientes 15 historias de usuario de GitHub:

| ID GitHub | Historia de usuario | Pilar CID | Relación o dependencia funcional |
| :---: | :--- | :---: | :--- |
| **HU-01** | Implementar la segmentación de la red corporativa | **C** | Arquitectura y direccionamiento definidos en `HU-08` |
| **HU-02** | Validar la recuperación de respaldos | **I / D** | Respaldos de configuración y datos |
| **HU-03** | Detectar modificaciones en archivos críticos | **I** | Archivos críticos y línea base de integridad |
| **HU-04** | Mantener disponible el portal ante la falla de un nodo | **D** | Infraestructura web y DMZ |
| **HU-09** | Proteger los accesos administrativos mediante mínimo privilegio | **C / I** | Segmentación y controles de acceso |
| **HU-10** | Proteger las comunicaciones y los datos mediante cifrado | **C / I** | Servicios y comunicaciones que requieren protección |
| **HU-11** | Garantizar la integridad de los registros y la sincronización horaria | **I** | Infraestructura de monitoreo y registros |
| **HU-12** | Controlar y versionar los cambios de configuración de la infraestructura | **I** | Repositorio y registro de cambios |
| **HU-13** | Implementar mecanismos de monitoreo y continuidad de los servicios críticos | **D / I** | Servicios e infraestructura crítica |
| **HU-18** | Restringir el acceso administrativo a dispositivos de red por origen y puerto | **C** | VLAN de gestión y reglas administrativas |
| **HU-19** | Implementar alta disponibilidad del gateway mediante CARP | **D** | Firewalls `BV-FW01` y `BV-FW02` |
| **HU-20** | Configurar el servicio DHCP | **D** | VLAN y gateways correspondientes |
| **HU-21** | Configurar el servicio DNS interno | **D** | Direccionamiento y servicios internos |
| **HU-22** | Sincronizar configuración y estados entre firewalls | **I / D** | Mecanismos `XMLRPC` y `pfsync` |
| **HU-23** | Implementar almacenamiento mediante RAIDZ2 | **I / D** | Infraestructura de almacenamiento TrueNAS |

### 3.1. Compromiso inicial y ampliación del backlog

La planeación original registraba seis historias como compromiso inicial:

* **`HU-01`:** Segmentación de red.
* **`HU-09`:** Protección de accesos administrativos.
* **`HU-10`:** Cifrado de comunicaciones y datos.
* **`HU-11`:** Integridad de registros y sincronización horaria.
* **`HU-12`:** Control y versionamiento de configuraciones.
* **`HU-13`:** Monitoreo y continuidad de servicios críticos.

Posteriormente, el backlog del milestone contempla también `HU-02`, `HU-03`, `HU-04` y `HU-18` a `HU-23`. Estas historias forman parte del alcance registrado en GitHub para el Sprint 2, pero su incorporación al milestone no permite asumir automáticamente que todas fueron estimadas, asignadas y comprometidas con la capacidad inicial.

### 3.2. Asignación y estimaciones

Las estimaciones, responsables y revisores deben conservarse únicamente cuando estén confirmados en el tablero o en los registros del equipo. No se asignan nuevos puntos ni responsables a las historias incorporadas posteriormente sin contar con esa información.

---

## 4. Criterios Técnicos de Aceptación y Umbrales Internos

* **Separación de estados:** Diferenciar entre controles diseñados, configurados y demostrados mediante pruebas reproducibles.
* **Alta disponibilidad del gateway:** Aplicar el criterio `DEC-H03`, aprobado el 20-11-2026, para la conmutación CARP entre `BV-FW01` y `BV-FW02`: pérdida de paquetes `≤ 1 %` y `RTO ≤ 10 segundos`.
* **Alta disponibilidad del portal:** Evaluar por separado la conmutación de los nodos web mediante Nginx y Keepalived. No trasladar automáticamente el umbral de CARP al portal; debe existir un umbral definido para esta historia.
* **Sincronización de firewalls:** Diferenciar la sincronización de configuración mediante `XMLRPC` de la sincronización de estados mediante `pfsync`.
* **Control de cambios:** Conservar el historial de modificaciones y relacionar los cambios con sus registros `CC-xx`.
* **Protección de información:** No publicar contraseñas, llaves privadas ni secretos en repositorios o respaldos de configuración compartidos.
* **Evidencias:** Cada resultado debe estar asociado con una prueba identificable y una evidencia real. Las pruebas fallidas, parciales o no ejecutadas deben conservar su estado.

---

## 5. Consideraciones de Seguimiento

Durante el Sprint se deben mantener actualizados los estados de las historias y las tareas en GitHub Projects, registrando bloqueos, dependencias y resultados de pruebas. Se deben considerar especialmente los siguientes aspectos identificados en las matrices del proyecto:

* La segmentación requiere pruebas negativas de acceso, incluida la denegación de acceso no autorizado a la base de datos.
* DHCP está configurado en `BV-FW01`, pero no se ha demostrado su continuidad ante la falla del firewall.
* Los nombres internos `srv1`, `web1` y `cid-nas` no resolvían en las comprobaciones registradas.
* La regla de acceso SSH a la VLAN de gestión, mediante el puerto `2226`, estaba pendiente de completar.
* La VPN con MFA no estaba configurada ni demostrada.
* La detección de modificaciones mediante FIM no estaba demostrada.
* Los registros centralizados y la sincronización horaria requerían validación.
* La prueba `FO-10` registró una pérdida de paquetes del `3,33 %`, superior al umbral aprobado para CARP.
* La transferencia efectiva de estados mediante `pfsync` requería verificación.
* La recuperación de respaldos requería completar la medición de RTO/RPO y revisar la vigencia de las configuraciones respaldadas.

> El seguimiento de estos puntos debe realizarse sin presentar como satisfactorio ningún control que todavía no cuente con evidencia suficiente.
