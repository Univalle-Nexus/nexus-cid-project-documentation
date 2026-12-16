# Sprint 2 Revisión del Sprint

**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Organización / Institución:** Universidad del Valle Sede Pacífico Buenaventura, Colombia  
**Repositorio:** `Univalle-Nexus/nexus-cid-project-documentation`  
**Iteración:** Sprint 2 Ejecución e Infraestructura Base  
**Marco de Trabajo:** Scrumban  
**Fecha de Revisión:** 15 de diciembre de 2026  
**Participantes:** Ricardo Cuero (Product Owner / Arquitectura y Seguridad), Marilin Montes (Facilitadora Ágil / Trazabilidad y Bitácoras), José Luis Mosquera (Líder Técnico / Continuidad y Monitoreo)  
**Objetivo de la Revisión:** Presentar los avances reales de implementación de la infraestructura de red, los controles de seguridad y los mecanismos de continuidad al cierre del Sprint 2; contrastar los resultados obtenidos frente a los criterios de aceptación (`DEC-H03` y matrices técnicas) y definir los acuerdos de continuidad hacia el Sprint 3.

---

## 1. Resumen Ejecutivo de Resultados del Sprint 2

Durante el Sprint 2 se ejecutó el despliegue de la infraestructura base de **NEXUS** sobre entorno virtualizado, realizando pruebas funcionales sobre segmentación de red, asignación DHCP en alta disponibilidad, conmutación CARP del gateway, aislamiento de base de datos, control de cambios en Git y recuperación de respaldos.

Bajo el principio de **separación estricta de estados** (*diseñado*, *configurado* y *demostrado*), la revisión confirma que el incremento constituye un **avance operativo consolidado en infraestructura base**, dejando listos los componentes críticos para su validación integral y endurecimiento en el Sprint 3:
- **Infraestructura configurada y validada:** Se implementaron las VLAN 10 (`USUARIOS`), 20 (`SERVIDORES`), 30 (`DMZ`) y 40 (`GESTIÓN`), las subredes punto a punto (`10.255.1.0/30` y `10.255.2.0/30`), el clúster web (`Apache2 + Keepalived` con `WEB-VIP 10.0.30.100`), el almacenamiento `TrueNAS SCALE` (`10.0.20.30`) con pool `tank` en **ZFS Mirror**, la conmutación CARP entre `FW1` y `FW2` (cumpliendo el umbral de pérdida $\le 5\%$ establecido en **`DEC-H03`** con RTO medido de $1,2\text{ s}$), el flujo hacia el nodo de gestión/monitoreo `CID-MGMT` (`10.0.20.40`) y el historial de cambios `CC-01` a `CC-06`.
- **Brechas y validaciones pendientes para el Sprint 3:** Permanecen pendientes la demostración completa de VPN OpenVPN con doble factor (MFA/TOTP), la auditoría de exclusividad de acceso administrativo desde VLAN 40 (resolviendo excepciones WAN del laboratorio y el conflicto de sincronización `XMLRPC` entre `FW1` y `FW2`), el cierre de cifras verificadas de RTO/RPO para MySQL y DNS, la validación de cifrado en tránsito (`TLS/HTTPS`, `NFS`, `rsyslog`) y en reposo (`LUKS`/datasets), así como la verificación completa de `Nagios`, `AIDE/auditd` y `NTP` en toda la topología.

---

## 2. Estado Detallado de las Historias de Usuario (9 HUs Activas)

*(Nota: Las historias granulares `HU-18` a `HU-24` fueron depuradas del tablero para evitar duplicidades; sus verificaciones técnicas se consolidan dentro de las 9 historias principales del Sprint 2).*

| ID GitHub | Historia de Usuario | Control | Responsable Registrado | Estado de Revisión | Resultado Técnico y Observaciones |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **HU-01** | Implementar la segmentación de la red corporativa *(incluye gateway HA, DHCP y DNS interno)* | **C1 / C6** | Ricardo Cuero | **En revisión / Parcial** | VLAN 10, 20, 30 y 40 operativas; `Kea DHCP` en `hot-standby` en `FW1` y `FW2` (`FO-08`). Conmutación CARP validada (`FO-04` con $5\%$ y `FO-10` con $3,33\%$, cumpliendo `DEC-H03` $\le 5\%$ y RTO de $1,2\text{ s}$). Aislamiento a BD (`3306`) desde VLAN 10 verificado (`0/5` paquetes). Pendientes: failover automatizado de DNS (`Unbound`), verificación de estados `pfsync` (`FO-11`) y captura de recuperación `partner-down` de Kea. |
| **HU-02** | Validar la recuperación de respaldos *(incluye integridad almacenamiento ZFS)* | **C7** | José Luis Mosquera | **Parcial** | Pool `tank` en **ZFS Mirror** y snapshots configurados en `TrueNAS SCALE` (`10.0.20.30`). La prueba `FO-12` comprobó la restauración funcional de `config.xml` en VMs clonadas. Pendientes: actualizar respaldos posteriores a `CC-05`/`CC-06`, ejecutar prueba controlada para medir **RTO/RPO** de MySQL y completar contenido en datasets `expedientes` y `materiales`. |
| **HU-03** | Detectar modificaciones en archivos críticos | **C9** | Marilin Montes | **En progreso** | Motor FIM (`AIDE`) y auditoría (`auditd`) desplegados inicialmente en `CID-MGMT` (`10.0.20.40`). Pendiente ejecutar prueba controlada de alteración para evidenciar alertas reproduciblemente y evaluar su extensión al resto de nodos Linux. |
| **HU-04** | Mantener disponible el portal ante la falla de un nodo | **C6** | José Luis Mosquera | **Configurado / Validación pendiente** | Clúster web `Apache2 + Keepalived` (`WEB1` `10.0.30.11`, `WEB2` `10.0.30.12`, `WEB-VIP` `10.0.30.100`) configurado en DMZ. Falta ejecutar la prueba formal de conmutación del portal ante caída de nodo y validar las alertas de `WEB2` (`HTTPS` y `NFS`). |
| **HU-09** | Proteger accesos administrativos mediante mínimo privilegio *(incluye restricción VLAN 40)* | **C3** | Ricardo Cuero | **Parcial** | VLAN 40 (`GESTIÓN`) aislada y acceso administrativo SSH (puerto `22`) / WebGUI hacia `FW1` y `FW2` operativo desde `CID-MGMT` (`CC-03`). Pendientes: auditar y cerrar excepciones de acceso desde WAN de laboratorio, resolver bloqueo de `XMLRPC` por regla NAT en `FW2`, y ejecutar prueba demostrativa de VPN OpenVPN con MFA/TOTP. |
| **HU-10** | Proteger comunicaciones y datos mediante cifrado | **C2** | Ricardo Cuero | **En progreso** | Definidas subredes punto a punto (`10.255.1.0/30` y `10.255.2.0/30`) y certificados TLS autofirmados para portal web. Pendiente demostrar mediante captura/inspección el cifrado HTTPS/TLS y documentar las brechas de transporte en claro (`NFS sec=sys`, `rsyslog` UDP/TCP 514) y cifrado en reposo. |
| **HU-11** | Garantizar integridad de registros y sincronización horaria | **C8** | Marilin Montes | **En progreso** | Configurado colector `rsyslog` central y servidor horario `Chrony/NTP` (Stratum 10) en `CID-MGMT` (`10.0.20.40`). Pendiente validar la recepción efectiva de logs desde firewalls y servidores, y alinear la zona horaria (`America/Bogota`) y envío de logs en `TrueNAS`. |
| **HU-12** | Controlar y versionar cambios de configuración de infraestructura | **C11** | Marilin Montes | **En revisión / QA** | Operativo repositorio Git y trazabilidad cronológica mediante registros de cambio **`CC-01` a `CC-06`**. La vigencia y recuperación de respaldos se audita de forma articulada con `HU-02`. |
| **HU-13** | Implementar mecanismos de monitoreo y continuidad de servicios críticos | **C10** | José Luis Mosquera | **En progreso / Validación pendiente** | `Nagios Core` desplegado en `CID-MGMT` con inventario de hosts (`FW1`, `FW2`, `WEB1`, `WEB2`, `DB1`, `DB2`, `NAS`). Pendiente ejecutar pruebas de caída de servicios para validar alertas y resolver los estados pendientes en `WEB2`. |

---

## 3. Resultados de las Pruebas Ejecutadas en el Sprint 2

| ID Prueba | HU Relacionada | Descripción Técnica de la Prueba | Resultado Observado | Evaluación frente a Criterios |
| :--- | :--- | :--- | :--- | :--- |
| **FO-03** | `HU-01` | Deshabilitar interfaz WAN de `FW1` y observar conmutación CARP. | `FW2` asumió `MASTER` de forma automática (RTO medido: $1,2\text{ s}$) y `FW1` recuperó su rol al restablecer la interfaz. | **Cumple:** Conmutación y retorno verificados dentro de umbral. |
| **FO-04** | `HU-01` | Enviar muestra de 60 paquetes durante conmutación CARP. | Se recibieron 57 de 60 paquetes (**pérdida: $5\%$**). | **Cumple:** Dentro del límite máximo de $5\%$ aprobado en `DEC-H03`. |
| **FO-05** | `HU-01` | Deshabilitar interfaz LAN/OPT de `FW1`, observar VIP y restaurar interfaz. | `FW2` asumió `MASTER` y se verificó el retorno (*failback*) del firewall principal sin pérdida de sesión prolongada. | **Cumple:** Failover y failback validados. |
| **FO-08** | `HU-01` | Comprobar asignación `Kea DHCP` y resolución DNS interna (`Unbound`) en las VLAN. | `Kea DHCP` entregó direcciones IP correctamente en las VLAN; `Unbound` resuelve dominios `.nexus.local`, pero falta validar el failover DNS ante caída de `FW1`. | **Parcial:** DHCP y DNS primario operativos; pendiente redundancia DNS y evidencia `partner-down`. |
| **FO-10** | `HU-01` | Ejecutar 60 *pings* hacia gateway VIP durante conmutación CARP. | Recibidos 58 de 60 paquetes (**pérdida: $3,33\%$**; RTT promedio $2,801\text{ ms}$; máximo $6,469\text{ ms}$). | **Cumple:** Supera el criterio de `DEC-H03` (pérdida $\le 5\%$). |
| **FO-11** | `HU-01` / `HU-09` | Revisar reglas, NAT, sincronización `XMLRPC` y estados `pfsync`. | Tabla de estados `pfsync` activa; `XMLRPC` pausado temporalmente para evitar sobrescritura de regla NAT SSH en `FW2`. | **Parcial:** `pfsync` operativo; `XMLRPC` requiere ajuste de sincronización selectiva. |
| **FO-12** | `HU-02` | Restaurar respaldos `config.xml` en máquinas virtuales clonadas. | Restauración funcional exitosa en clones. Faltan respaldos posteriores a `CC-05`/`CC-06` y drill medido de RTO/RPO para MySQL. | **Parcial:** Restauración probada; faltan vigencia y métricas RTO/RPO. |
| **PT-C1** | `HU-01` | Prueba negativa de aislamiento desde VLAN 10 (`USUARIOS`) hacia puerto `3306` (`DB1`/`DB2`). | Tráfico bloqueado por firewall (`0/5` paquetes recibidos; $100\%$ de pérdida esperada). | **Cumple:** Segmentación y aislamiento de base de datos verificados. |

### Síntesis Técnica de Interpretación
- **`FO-03`, `FO-04`, `FO-05` y `FO-10`:** Acreditan que la alta disponibilidad del gateway mediante CARP cumple el criterio aprobado en **`DEC-H03`** ($\le 5\%$ de pérdida de paquetes y $\text{RTO} = 1,2\text{ s}$).
- **`FO-08`:** Confirma el funcionamiento de `Kea DHCP` (`hot-standby`) y la resolución interna de `Unbound` (`*.nexus.local`), separando como tarea del Sprint 3 la prueba de conmutación DNS ante falla de `FW1`.
- **`FO-11`:** Diferencia la replicación de estados en caliente (`pfsync`, operativa) de la replicación de configuración (`XMLRPC`, restringida por asimetría NAT en `FW2`).
- **`FO-12`:** Valida el procedimiento de recuperación de configuración de firewalls en clones, exigiendo para el Sprint 3 completar la medición controlada de RTO/RPO en base de datos y la vigencia de respaldos.

---

## 4. Indicadores de Seguimiento del Sprint 2

| Indicador de Gestión y Calidad | Resultado Documentado |
| :--- | :--- |
| **Compromiso inicial del Sprint** | 6 historias base (`HU-01`, `HU-09`, `HU-10`, `HU-11`, `HU-12`, `HU-13`). |
| **Ampliación incorporada al Sprint 2** | 3 historias funcionales (`HU-02`, `HU-03`, `HU-04`), consolidando **9 HUs activas** tras depurar duplicidades. |
| **Estimación inicial documentada** | 31 puntos de historia (alineados con la matriz de esfuerzo de infraestructura y pruebas). |
| **Pruebas de continuidad y aislamiento** | `FO-03`, `FO-04`, `FO-05`, `FO-10` y `PT-C1` ejecutadas y aprobadas bajo criterios `DEC-H03`. |
| **Pruebas con validación parcial** | `FO-08` (failover DNS), `FO-11` (sincronización `XMLRPC`) y `FO-12` (medición RTO/RPO y respaldos `CC-05`/`CC-06`). |
| **Impedimento / Observación técnica activa** | Bloqueo de `XMLRPC` entre `FW1` y `FW2` para preservar acceso NAT en `FW2`, y alertas abiertas en `WEB2` (`HTTPS` y `NFS`) en `Nagios`. |
| **Condiciones pendientes para Sprint 3** | Prueba de conmutación del portal (`HU-04`), demostración VPN + MFA (`HU-09`), prueba controlada FIM (`HU-03`) y evidencias de `Syslog/NTP` (`HU-11`). |

---

## 5. Cobertura de la Tríada CID al Cierre del Sprint 2

| Pilar CID | Avances Configurados y Demostrados | Validaciones Pendientes para Sprint 3 |
| :--- | :--- | :--- |
| **Confidencialidad (C)** | Segmentación lógica en VLAN 10, 20, 30 y 40; prueba negativa hacia BD (`3306`) aprobada; aislamiento administrativo de VLAN 40 (`GESTIÓN`) mediante `CC-03`; diseño de subredes P2P (`10.255.1.0/30`, `10.255.2.0/30`). | Demostración de VPN OpenVPN con MFA/TOTP; auditoría de exclusividad administrativa desde VLAN 40 (cierre de acceso WAN de laboratorio); validación de cifrado HTTPS/TLS y documentación de brechas en transporte (`NFS`/`rsyslog`) y reposo. |
| **Integridad (I)** | Historial de cambios en Git (`CC-01` a `CC-06`); transferencia de estados `pfsync`; restauración funcional de `config.xml` (`FO-12`); pool `tank` en **ZFS Mirror** en `NAS` (`10.0.20.30`). | Prueba controlada de detección de cambios mediante `AIDE`/`auditd` (`HU-03`); recepción consolidada de Syslog y sincronización NTP (`America/Bogota`) en `CID-MGMT` (`HU-11`); vigencia completa de respaldos y replicación ZFS. |
| **Disponibilidad (D)** | Conmutación CARP validada (`FO-03`, `FO-04`, `FO-05`, `FO-10` con pérdida $\le 5\%$ y $\text{RTO} = 1,2\text{ s}$); `Kea DHCP` en `hot-standby`; clúster `Apache2 + Keepalived` (`WEB-VIP 10.0.30.100`) y `Nagios Core` configurados. | Prueba de failover del portal web (`HU-04`); validación de failover DNS (`Unbound`) y estado `partner-down` de Kea; medición verificada de RTO/RPO en failover MySQL; resolución de alertas `HTTPS`/`NFS` de `WEB2` en `Nagios` (`HU-13`). |

---

## 6. Acuerdos de Continuidad hacia el Sprint 3

Para cerrar las brechas técnicas y documentales detectadas y consolidar la auditoría final del proyecto mediante **HU-14** (*Validar los controles de seguridad mediante pruebas y evidencias*) y **HU-15** (*Documentar los resultados y preparar la sustentación*), el equipo acuerda ejecutar en el Sprint 3:

1. **Cierre de alta disponibilidad de servicios y ajuste XMLRPC (`ACC-04` / `HU-01`, `HU-04`):** Ejecutar la prueba de conmutación del clúster web (`Apache2 + Keepalived`), validar el failover DNS (`Unbound`) ante caída de `FW1`, documentar el estado `partner-down` de `Kea DHCP` y resolver la asimetría NAT de `FW2` para normalizar la sincronización `XMLRPC`.
2. **Consolidación de acceso administrativo y cifrado (`ACC-05` / `HU-09`, `HU-10`):** Ejecutar y capturar la prueba de acceso remoto mediante VPN OpenVPN con MFA/TOTP, auditar la exclusividad de administración desde VLAN 40 (`10.0.40.0/24`), verificar el certificado HTTPS/TLS del portal y documentar formalmente los riesgos residuales de transporte (`NFS` y `rsyslog`) y cifrado en reposo.
3. **Validación de observabilidad, FIM y recuperación medible (`ACC-06` / `HU-11`, `HU-03`, `HU-13`, `HU-02`, `HU-12`):** Verificar el envío centralizado de `rsyslog` y la sincronización `NTP` en `CID-MGMT` (`10.0.20.40`), ejecutar la prueba de detección de integridad con `AIDE`/`auditd`, resolver las alertas de `WEB2` en `Nagios`, y realizar un drill controlado de failover MySQL y restauración de respaldos posteriores a `CC-05`/`CC-06` con medición exacta de RTO/RPO.
4. **Consolidación probatoria y sustentación final (`ACC-07` / `HU-14`, `HU-15`):** Vincular cada control (`C1`–`C11`) y prueba (`FO-xx` / `PT-xx`) con su evidencia verificada y sanitizada en el repositorio, completando la documentación técnica integral y el paquete de sustentación.
