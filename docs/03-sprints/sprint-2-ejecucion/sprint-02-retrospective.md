# Sprint 2 — Retrospectiva del Sprint 

**Proyecto:** NEXUS — Red Corporativa Descentralizada con Enfoque en la Tríada CID  
**Organización / Institución:** Universidad del Valle — Sede Pacífico (Buenaventura, Colombia)  
**Repositorio:** `Univalle-Nexus/nexus-cid-project-documentation`  
**Iteración:** Sprint 2 — Ejecución e Infraestructura Base  
**Marco de Trabajo:** Scrumban  
**Facilitadora:** Marilin Montes  
**Participantes:** Ricardo Cuero, Marilin Montes, José Luis Mosquera  
**Foco:** Evaluación técnica y de proceso del trabajo ejecutado, análisis de desviaciones en pruebas y definición de acciones de mejora para el cierre de controles CID en el Sprint 3.

---

## 1. Análisis Integral del Equipo (Proceso y Riesgos Técnicos)

| Dimensión | Hallazgo del Equipo |
| :--- | :--- |
| **Práctica a mantener (Keep)** | **Transparencia técnica y rigor probatorio:** Diferenciar explícitamente entre controles *diseñados*, *configurados* y *demostrados*. Se conservan los resultados reales de las pruebas (incluyendo el incumplimiento del umbral de pérdida de paquetes en `FO-04` y `FO-10`) sin maquillar validaciones incompletas. Asimismo, se mantiene la trazabilidad cronológica mediante los registros de cambio **`CC-01` a `CC-06`** y procedimientos **`PROC-ADM` / `PROC-REC`**. |
| **Dificultad técnica (Problem)** | **Ausencia de marcas de tiempo exactas y condiciones previas:** La falta de *timestamps* precisos durante las pruebas de conmutación impidió calcular el RTO exacto en `FO-03`, `FO-05` y `FO-10`. Además, algunas pruebas no pudieron completarse por falta de parámetros, autorizaciones previas o condiciones de ejecución controladas. |
| **Dificultad de seguimiento (Drop)** | **Desfase entre tablero y ejecución real:** Se crearon historias granulares redundantes (`HU-19` a `HU-24`) y faltó mantener actualizados los responsables, estimaciones en puntos y estados en GitHub Projects, lo que impidió validar la capacidad real de 31 puntos y medir el cumplimiento exacto del flujo Scrumban. |
| **Riesgo de disponibilidad (`HU-01` / `C6`)** | **Incumplimiento del umbral `DEC-H03` en CARP:** Aunque se observó la conmutación entre `BV-FW01` y `BV-FW02`, la prueba `FO-04` registró una pérdida del **$5\%$** y `FO-10` del **$3,33\%$**, superando el límite aprobado de **$\le 1\%$** (`DEC-H03`). La alta disponibilidad del gateway aún no cumple el criterio de aceptación. |
| **Riesgo en servicios de red (`HU-01` / `C1`)** | **Continuidad DHCP y resolución DNS incompletas:** `Kea DHCP` opera únicamente en `BV-FW01` sin demostración de continuidad ante falla del firewall, y los nombres internos `srv1`, `web1` y `cid-nas` no resolvieron en las comprobaciones registradas. |
| **Riesgo de integridad y recuperación (`HU-01`, `HU-02` / `C6`, `C7`)** | **Vacíos en `pfsync` y métricas RTO/RPO:** La restauración de respaldos se probó en máquinas virtuales clonadas sin medir **RTO/RPO**, y los respaldos XML disponibles no reflejan todos los cambios posteriores (`CC-xx`). Asimismo, no se verificó la transferencia efectiva de sesiones activas mediante `pfsync`. |
| **Riesgo de seguridad (`HU-03`, `HU-09`, `HU-10`, `HU-11` / `C2`, `C3`, `C8`, `C9`)** | **Controles pendientes de demostración completa:** Permanecen pendientes la regla SSH por puerto **`2226`** hacia VLAN 40 (`MGMT`), la demostración integral de VPN con MFA (`OpenVPN + FreeRADIUS + TOTP`), el cifrado integral en todos los canales internos, la alerta FIM (`AIDE / Wazuh`) y la validación cruzada de `rsyslog` y `chrony` (NTP). |

---

## 2. Resultados y Aprendizajes de las Pruebas Ejecutadas

| Prueba | HU Asociada | Resultado Observado | Aprendizaje o Mejora Necesaria |
| :---: | :---: | :--- | :--- |
| **FO-03** | `HU-01` | `BV-FW02` asumió el estado `MASTER` tras deshabilitar la interfaz WAN de `BV-FW01`, pero el RTO exacto no fue verificable. | Incorporar marcas de tiempo exactas (`date +%s.%N`) antes y después de la falla para medir el RTO de forma objetiva. |
| **FO-04** | `HU-01` | Se recibieron 57 de 60 paquetes durante la conmutación, registrando una pérdida del **$5\%$**. | Revisar parámetros de anuncios CARP/virtualización y repetir la prueba bajo el umbral `DEC-H03` ($\le 1\%$). |
| **FO-05** | `HU-01` | `BV-FW02` asumió `MASTER` al deshabilitar `OPT2` de `BV-FW01` y se observó el retorno (*failback*) del firewall principal. | Completar la medición temporal del RTO y conservar evidencia estructurada tanto de la conmutación como del retorno. |
| **FO-08** | `HU-01` | `Kea DHCP` entregó direcciones IP en las VLAN verificadas, pero la resolución DNS interna (`srv1`, `web1`, `cid-nas`) permaneció incompleta. | Separar las validaciones de DHCP y DNS, completar los registros de zona interna y demostrar continuidad de DHCP ante caída de `BV-FW01`. |
| **FO-10** | `HU-01` | Se recibieron 58 de 60 paquetes, con pérdida del **$3,33\%$**, RTT medio de $2,801\text{ ms}$ y máximo de $6,469\text{ ms}$. | El resultado incumple el límite máximo del $1\%$ (`DEC-H03`). Se requiere aislar la causa en VirtualBox/CARP y repetir la medición. |
| **FO-11** | `HU-01` | Se revisaron reglas, NAT y sincronización XMLRPC/pfsync, pero no se demostró la transferencia efectiva de estados activos. | Diferenciar la sincronización de configuración (`XMLRPC`) de la transferencia de estados (`pfsync`) y validar ambas con sesiones activas. |
| **FO-12** | `HU-02` | Se ejecutó restauración de respaldos en VMs clonadas, pero los archivos XML no incluían todos los cambios posteriores y no se midieron RTO/RPO. | Definir la vigencia de cada respaldo respecto a `CC-xx`, documentar el punto histórico aceptado y medir formalmente RTO y RPO con hashes `SHA-256`. |

> **Nota técnica de interpretación estadística:** Observar que un nodo cambia de estado no demuestra por sí solo el cumplimiento del umbral de disponibilidad. En una muestra estándar de **60 paquetes** (1 paquete/segundo), la pérdida de **1 solo paquete equivale al $1,67\%$**, lo cual ya supera el límite máximo del **$1\%$** aprobado en `DEC-H03`. Por tanto, cumplir el criterio exige **0 paquetes perdidos ($60/60$ recibidos)** o ampliar la ventana de muestreo bajo condiciones controladas con pérdida $\le 1\%$.

---

## 3. Lecciones Aprendidas del Equipo

1. **Configurar no equivale a demostrar:** La puesta en marcha de un servicio o mecanismo de redundancia no valida su cumplimiento hasta que supera pruebas reproducibles dentro de los umbrales aprobados.
2. **Diseño previo de pruebas:** Toda prueba debe definir antes de su ejecución: nodo origen, destino, servicio/puerto, métrica objetivo, duración, marcas de tiempo y autorizaciones requeridas.
3. **Separación de mecanismos de resiliencia:** La sincronización de configuración (`XMLRPC`), la transferencia de estados (`pfsync`), la conmutación del gateway (`CARP`), la continuidad de `Kea DHCP` y la disponibilidad del portal web (`Nginx + Keepalived`) son controles distintos que requieren pruebas y umbrales independientes.
4. **Vigencia y trazabilidad de respaldos:** Todo respaldo (`XML` o snapshot ZFS) debe relacionarse con el último registro de cambio **`CC-xx`** que contiene, evitando restaurar configuraciones desactualizadas.
5. **Evidencia inmediata y tablero depurado:** El tablero de GitHub Projects debe mantenerse libre de historias duplicadas y reflejar el estado real de las pruebas, sin cerrar historias por fecha calendario sino por cumplimiento efectivo de sus criterios de aceptación.

---

## 4. Plan de Acción de Mejora para el Sprint 3

Las siguientes acciones consolidan los pendientes técnicos y de proceso identificados en el Sprint 2, alineados exclusivamente con las Historias de Usuario activas del proyecto:

| ID | Acción de Mejora Concreta | Historias Relacionadas | Responsable | Compromiso | Criterio de Verificación |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **ACC-04** | Revisar parámetros de CARP y tarjetas de red virtuales en `BV-FW01`/`BV-FW02`; repetir `FO-10` con marcas de tiempo precisas y verificar por separado `XMLRPC` y `pfsync`. | `HU-01` | Ricardo Cuero / José Luis Mosquera | Día 2 del Sprint 3 | Pérdida de paquetes $\le 1\%$, $\text{RTO} \le 10\text{ s}$ (`DEC-H03`) y transferencia de estados `pfsync` demostrada. |
| **ACC-05** | Completar y validar la regla SSH por el puerto **`2226`** hacia VLAN 40 (`MGMT`); demostrar VPN con MFA (`OpenVPN + FreeRADIUS + TOTP`), completar registros DNS internos (`srv1`, `web1`, `cid-nas`) y probar continuidad de `Kea DHCP`. | `HU-09`, `HU-01` | Ricardo Cuero | Día 3 del Sprint 3 | Acceso administrativo restringido por origen/puerto `2226`; autenticación VPN/MFA validada; resolución DNS interna operativa y continuidad DHCP verificada. |
| **ACC-06** | Completar el cifrado integral en canales internos (`HU-10`), validar centralización de logs (`rsyslog`) y hora NTP (`chrony`), demostrar alertas FIM (`AIDE / Wazuh`) y monitoreo (`Nagios`), y auditar vigencia de respaldos (`CC-xx`) midiendo RTO/RPO. | `HU-10`, `HU-11`, `HU-03`, `HU-13`, `HU-02`, `HU-12` | Marilin Montes | Día 4 del Sprint 3 | Evidencia de tráfico cifrado, recepción de logs con marca horaria sincronizada, alerta FIM/Nagios activa y respaldos con hashes `SHA-256` y RTO/RPO medidos. |
| **ACC-07** | Depurar GitHub Projects (manteniendo únicamente las HUs activas), ejecutar las pruebas pendientes de validación integral y consolidar la matriz de trazabilidad y evidencias para la sustentación final. | `HU-14`, `HU-15` | José Luis Mosquera | Cierre del Sprint 3 | 100% de fichas de prueba documentadas con evidencia real vinculada, hallazgos cerrados o documentados como riesgo residual y paquete de sustentación listo. |

---

## 5. Reglas de Seguimiento para el Sprint 3

* **Trazabilidad en tablero:** Cada acción (`ACC-04` a `ACC-07`) se desglosa en subtareas verificables dentro de GitHub Projects vinculadas a su Historia de Usuario correspondiente.
* **Gestión temprana de bloqueos:** Cualquier falta de parámetros, puertos o autorizaciones se reporta antes de programar la prueba para evitar ejecuciones incompletas.
* **Historial íntegro de re-pruebas:** Las pruebas fallidas o fuera de umbral (como `FO-04` y `FO-10`) se repiten tras aplicar correcciones, conservando el registro histórico tanto del fallo inicial como de la validación exitosa.
* **Criterio estricto de cierre:** Ninguna historia se marca como `Done` sin evidencia sanitizada almacenada en el repositorio y vinculada a su ficha de prueba correspondiente.

---

**Resultado de la Retrospectiva:** El Sprint 2 permitió consolidar la arquitectura base y ejecutar las primeras pruebas reales de conmutación, segmentación y recuperación, revelando con transparencia desviaciones técnicas concretas (como la pérdida del $3,33\%$ en `FO-10`, la falta de medición de RTO/RPO y los pendientes de DNS, puerto SSH `2226`, MFA y FIM). El Sprint 3 se enfocará en ejecutar las acciones `ACC-04` a `ACC-07` para cerrar estas brechas y respaldar con evidencia verificable cada control de la tríada CID.
