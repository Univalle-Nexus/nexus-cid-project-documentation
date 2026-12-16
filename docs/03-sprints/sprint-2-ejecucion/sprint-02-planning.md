# Sprint 2 Sprint Planning Planeación de Iteración

**Proyecto:** NEXUS Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Organización / Institución:** Universidad del Valle  Sede Pacífico (Buenaventura, Colombia)  
**Repositorio:** `Univalle-Nexus/nexus`  
**Iteración:** Sprint 2  Ejecución e Infraestructura Base  
**Marco de Trabajo:** Scrumban  
**Plataforma de Despliegue:** VirtualBox Entorno virtualizado multisegmento  

---

## 1. Objetivo del Sprint Sprint Goal

> *Avanzar en la implementación y validación técnica de la infraestructura de red y los controles de seguridad de NEXUS sobre la arquitectura definida en el Sprint 1 abarcando la segmentación corporativa mediante VLAN 10, 20, 30 y 40, alta disponibilidad perimetral y continuidad del portal web Nginx + Keepalived, acceso administrativo bajo mínimo privilegio, cifrado de comunicaciones, monitoreo continuo, registros centralizados con sincronización horaria, integridad de archivos críticos, recuperación de respaldos y control de cambios dejando evidencia verificable de las configuraciones, pruebas ejecutadas y hallazgos que requieran corrección o validación posterior.*

---

## 2. Capacidad del Equipo 


| Integrante | Rol Scrumban | Enfoque de Trabajo 
|

| **Ricardo Cuero** | Responsable de Producto (PO) | Coordinación de prioridades y actividades de infraestructura y seguridad | 
| **Marilin Montes** | Facilitador Ágil | Seguimiento del tablero, documentación, integridad y trazabilidad |
| **José Luis Mosquera** | Líder Técnico | Coordinación técnica, pruebas y verificación de controles | 
| **Total Equipo** | 3 | **Flujo continuo controlado** | 

---

## 3. Alcance Técnico e Infraestructura de Referencia

La ejecución del Sprint 2 se articula sobre los siguientes componentes y segmentos de red del entorno NEXUS:

* **Perímetro Redundante :** Firewalls `BV-FW01` y `BV-FW02` pfSense CE 2.7.2 operando con conmutación de gateway mediante CARP, sincronización de configuración vía XMLRPC, transferencia de estados mediante pfsync y asignación de direcciones con Kea DHCP.
* **Segmentación Lógica VLANs:**
   **VLAN 10:** Usuarios
   **VLAN 20:** Servidores
   **VLAN 30:** DMZ
   **VLAN 40:** Gestión `MGMT`
   **Segmento dedicado:** Sincronización `SYNC`
* **Nodos de Servicios, Almacenamiento y Seguridad:** `CID-MGMT` gestión y bastión, `SRV1` y `SRV2` DNS BIND, AdGuard Home, MySQL 9.7.4 con replicación GTID, `WEB1` y `WEB2` Portal corporativo con Nginx + Keepalived, `TrueNAS SCALE` Almacenamiento ZFS `RAIDZ2` y snapshots y nodo de seguridad `Wazuh`.

---

## 4. Product Backlog del Sprint 2 (9 Historias de Usuario Activas)

Tras la depuración del tablero para eliminar duplicidades y desgloses redundantes, el Sprint 2 concentra su alcance en **9 Historias de Usuario principales** alineadas directamente con los controles técnicos `C1` a `C11`:

### 4.1. Compromiso Inicial del Sprint 6 Historias Base

| ID GitHub | Historia de Usuario | Pilar CID | Control | Relación o Dependencia Funcional |
| :--- | :--- | :---: | :---: | :--- |
| **HU-01** | Implementar la segmentación de la red corporativa | C | **C1** | Arquitectura y direccionamiento definidos en `HU-08` (VLAN 10, 20, 30, 40, perímetro HA, DHCP y DNS interno). |
| **HU-09** | Proteger los accesos administrativos mediante mínimo privilegio | C / I | **C3** | Segmentación, RBAC, restricción hacia VLAN 40 `MGMT` y acceso remoto `OpenVPN` + `FreeRADIUS` + `TOTP`. |
| **HU-10** | Proteger las comunicaciones y los datos mediante cifrado | C / I | **C2** | Servicios y comunicaciones críticas (`MySQL 9.7.4` GTID+TLS, `Nginx` HTTPS, `OpenVPN`). |
| **HU-11** | Garantizar la integridad de los registros y la sincronización horaria | I | **C8** | Infraestructura de monitoreo, `rsyslog` centralizado y sincronización `chrony` (NTP). |
| **HU-12** | Controlar y versionar los cambios de configuración de la infraestructura | I | **C11** | Repositorio Git de configuraciones y registro formal de cambios (`CC-xx`). |
| **HU-13** | Implementar mecanismos de monitoreo y continuidad de los servicios críticos | D / I | **C10** | Supervisión continua mediante `Nagios Core` y detección `Suricata IDS`. |

### 4.2. Ampliación del Backlog Incorporada al Sprint (3 Historias)

| ID GitHub | Historia de Usuario | Pilar CID | Control | Relación o Dependencia Funcional |
| :--- | :--- | :---: | :---: | :--- |
| **HU-02** | Validar la recuperación de respaldos | I / D | **C7** | Almacenamiento ZFS `RAIDZ2` y respaldos en `TrueNAS SCALE` (`PROC-REC`, medición RTO/RPO). |
| **HU-03** | Detectar modificaciones en archivos críticos | I | **C9** | Archivos críticos y línea base de integridad FIM (`AIDE` / `Wazuh`). |
| **HU-04** | Mantener disponible el portal ante la falla de un nodo | D | **C6** | Infraestructura web en VLAN 30 DMZ (`WEB1`, `WEB2`, Nginx + Keepalived VIP `10.0.30.10`). |

> **Regla de asignación y estimación:** Las estimaciones en puntos, responsables y revisores se conservan únicamente cuando están confirmados en el tablero o en las matrices del equipo. No se asignan puntos ni responsables ficticios a las historias incorporadas posteriormente.

---

## 5. Desglose Técnico de Ejecución por Historia de Usuario

### HU-01 — Implementar la segmentación de la red corporativa (`Control C1` y soporte `C6`)
 **Tareas técnicas:**
1. Verificar interfaces y reglas de filtrado para VLAN 10 (Usuarios), VLAN 20 (Servidores), VLAN 30 (DMZ) y VLAN 40 (Gestión) en `BV-FW01` y `BV-FW02`.
 2. Validar la conmutación CARP del gateway perimetral bajo el acuerdo **`DEC-H03`**, remediando el hallazgo previo de la prueba `FO-10` , así como la sincronización diferenciada de XMLRPC (configuración) y pfsynce (estados).
3. Verificar la continuidad de asignación Kea DHCP ante caída de `BV-FW01` y corregir la resolución interna en DNS para `srv1`, `web1` y `cid-nas`.
 4. Aplicar política *Default Deny* entre segmentos y ejecutar **pruebas negativas** confirmando el bloqueo desde VLAN 10 hacia bases de datos (`3306`) en VLAN 20, registrando los paquetes denegados.

### HU-02 — Validar la recuperación de respaldos `Control C7`
 *Tareas técnicas:**
  1. Verificar la salud del almacenamiento ZFS `RAIDZ2`en `TrueNAS SCALE` (estado del pool, indicadores SMART y *scrub*) y la vigencia de las configuraciones respaldadas.
  2. Ejecutar restauración controlada de respaldos siguiendo el procedimiento `PROC-REC`.
  3. Comparar sumas de verificación `SHA-256` entre origen y destino restaurado y medir formalmente los tiempos RTO y RPO.

### HU-03 — Detectar modificaciones en archivos críticos (`Control C9`)
 **Tareas técnicas:**
  1 Definir el inventario de rutas críticas del sistema (`/etc/passwd`, `/etc/shadow`, `/etc/ssh/sshd_config`, `/etc/nginx/`, `/etc/mysql/`).
  2 Inicializar la línea base criptográfica FIM (**AIDE / Wazuh**).
  3 Ejecutar una modificación controlada sobre un archivo supervisado y comprobar que la alerta registre host afectado, ruta, hash y fecha.

### HU-04 — Mantener disponible el portal ante la falla de un nodo (`Control C6`)
 **Tareas técnicas:**
  1. Configurar **Nginx** y **Keepalived (VRRP)** con la dirección virtual **`10.0.30.10`** entre `WEB1` `MASTER` y `WEB2` `BACKUP` en VLAN 30.
  2. Detener un nodo y medir el tiempo de conmutación de la VIP bajo un umbral específico definido para el portal web (sin trasladar mecánicamente el umbral de CARP).
  3. Validar la recuperación tras el retorno del nodo principal.

### HU-09 — Proteger los accesos administrativos mediante mínimo privilegio `Control C3`
 **Tareas técnicas:**
  1. Definir perfiles RBAC bajo el principio de mínimo privilegio (`PROC-ADM`).
  2. Configurar y demostrar el acceso remoto seguro mediante **OpenVPN + FreeRADIUS + TOTP** (MFA obligatorio).
  3. Restringir el acceso administrativo SSH hacia `CID-MGMT` (VLAN 40) por orígenes autorizados y puerto correspondiente (dando seguimiento al bloqueo pendiente en puerto `2226` para cierre definitivo).
  4. Ejecutar matriz de pruebas de acceso permitido y denegado.

### HU-10 — Proteger las comunicaciones y los datos mediante cifrado (`Control C2`)
 **Tareas técnicas:**
  1. Desplegar certificados X.509 internos para servicios críticos.
  2. Habilitar cifrado en tránsito MySQL 9.7.4** replicación GTID con TLS obligatorio, HTTPS en Nginx y túnel OpenVPN y protección en reposo.
  3. Comprobar mediante captura de tráfico `tcpdump` / `openssl` la ausencia de credenciales o datos en texto plano.

### HU-11 — Garantizar la integridad de los registros y la sincronización horaria (`Control C8`)
 **Tareas técnicas:**
  1. Sincronizar los relojes de todos los nodos mediante **chrony NTP** contra una referencia horaria común.
  2. Centralizar bitácoras en **rsyslog** y restringir permisos de escritura sobre los registros para evitar alteraciones.
  3. Generar eventos de prueba y validar su recepción en tiempo real con marca horaria consistente.

### HU-12 — Controlar y versionar los cambios de configuración (`Control C11`)
**Tareas técnicas:**
  1. Versionar archivos de configuración sanitizados (sin contraseñas ni llaves privadas) en el repositorio Git.
  2. Vincular cada modificación controlada con su registro formal **`CC-xx`**.
  3. Ejecutar una prueba de reversión (*rollback*) hacia una versión anterior comprobando la recuperación de configuración.

### HU-13 — Implementar mecanismos de monitoreo y continuidad de servicios (`Control C10`)
 **Tareas técnicas:**
  1. Configurar **Nagios Core** y **Suricata IDS** para supervisar disponibilidad de hosts y servicios críticos (VIP `10.0.30.10`, MySQL `3306`, DNS `53`, NFS, SSH).
  2. Definir umbrales de advertencia y criticidad (`WARNING` / `CRITICAL`).
  3. Simular la interrupción de un servicio crítico y comprobar la detección y generación de alerta.

---

## 6. Criterios Técnicos de Aceptación y Umbrales Internos

1 **Separación estricta de estados:** Diferenciar explícitamente entre controles diseñados, configurados y demostrados mediante pruebas reproducibles.
3 **Umbral de Alta Disponibilidad del Gateway (`DEC-H03`, aprobado 20-11-2026):** Conmutación CARP entre `BV-FW01` y `BV-FW02` con pérdida de paquetes.
4 **Umbral de Alta Disponibilidad del Portal Web (`HU-04`):** Evaluar de manera independiente la conmutación VRRP entre `WEB1` y `WEB2` bajo un umbral propio documentado para el servicio HTTP/HTTPS.
5 **Diferenciación de sincronización en firewalls (`HU-01`):** Validar independientemente XMLRPC (sincronización de configuración) y pfsync (sincronización de estados).
6 **Trazabilidad de cambios (`HU-12`):** Conservar historial completo en Git y vincular las modificaciones con sus registros `CC-xx`.
7 **Protección de secretos:** Prohibido almacenar contraseñas, llaves privadas `.key` o tokens semilla en repositorios o respaldos compartidos.
8 **Rigor probatorio:** Cada resultado debe vincularse a una ficha de prueba identificable `PT-xx` / `FO-xx` y evidencia real; las pruebas fallidas, parciales o no ejecutadas conservan su estado real sin maquillarse como aprobadas.

---

## 7. Matriz de Seguimiento de Hallazgos y Brechas Activas

Durante la ejecución del Sprint 2 se realiza seguimiento prioritario sobre los siguientes puntos críticos identificados en las matrices del proyecto hasta contar con evidencia suficiente de cierre:

| # | Hallazgo / Brecha Técnica Identificada | HU Asociada | Acción de Verificación Requerida |
| :---: | :--- | :---: | :--- |
| **1** | La prueba `FO-10` registró una pérdida de paquetes del **$3,33\%$**, superando el umbral aprobado (`DEC-H03` $\le 1\%$). | `HU-01` | Ajustar parámetros CARP/red virtual y repetir medición hasta cumplir $\le 1\%$ y $\text{RTO} \le 10\text{ s}$. |
| **2** | La transferencia efectiva de estados activos mediante `pfsync` requiere verificación funcional. | `HU-01` | Validar persistencia de sesiones activas en la tabla de estados durante failover. |
| **3** | Kea DHCP está configurado en `BV-FW01`, pero falta demostrar continuidad ante caída del firewall. | `HU-01` | Ejecutar prueba de asignación DHCP con `BV-FW01` fuera de línea. |
| **4** | Los nombres internos `srv1`, `web1` y `cid-nas` no resolvían en comprobaciones previas. | `HU-01` | Corregir zonas DNS internas y evidenciar `nslookup`/`dig` desde clientes. |
| **5** | Faltan pruebas negativas de segmentación (bloqueo de acceso no autorizado a BD). | `HU-01` | Ejecutar intento de conexión desde VLAN 10 a puerto `3306` y capturar rechazo en firewall. |
| **6** | Regla de acceso SSH hacia VLAN 40 (`MGMT`) por puerto **`2226`** pendiente de completar. | `HU-09` | Documentar bloqueo y completar regla/reenvío `2226` para cierre definitivo. |
| **7** | VPN con MFA (`OpenVPN` + `FreeRADIUS` + `TOTP`) pendiente de configuración y demostración completa. | `HU-09` | Completar integración MFA y capturar flujo de autenticación exitoso y fallido. |
| **8** | Detección de modificaciones mediante FIM (`AIDE` / `Wazuh`) pendiente de demostración. | `HU-03` | Ejecutar alteración controlada de archivo crítico y capturar alerta generada. |
| **9** | Registros centralizados (`rsyslog`) y sincronización horaria (`chrony`) requieren validación cruzada. | `HU-11` | Verificar `chronyc tracking` y recepción de eventos de prueba en colector central. |
| **10** | Recuperación de respaldos requiere completar medición de **RTO/RPO** y revisar vigencia de configuraciones respaldadas. | `HU-02` | Ejecutar `PROC-REC`, medir tiempos y validar hashes `SHA-256` y vigencia. |

---

## 8. Definition of Done del Sprint 2

Una Historia de Usuario se considera terminada únicamente cuando cumple todos los siguientes criterios:
1. **Estado verificado:** El control ha pasado de *diseñado/configurado* a *demostrado* mediante prueba reproducible.
2. **Umbrales cumplidos:** Se satisfacen los criterios técnicos aplicables (incluyendo `DEC-H03` cuando corresponda).
3. **Evidencia almacenada:** Capturas de pantalla y salidas de consola sanitizadas publicadas en `docs/sprint-2/evidencias/HU-XX/` y vinculadas a su ficha de prueba.
4. **Transparencia documental:** Cualquier bloqueo, desviación o prueba parcial queda explícitamente documentado en la **Sprint Review** y en las matrices del proyecto.
