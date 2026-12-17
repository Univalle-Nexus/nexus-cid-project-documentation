# Matriz de Amenazas y Vulnerabilidades — NEXUS

- **Issue vinculado:** `HU-16`
- **Milestone:** `Sprint 1 - Planeación`
- **Cobertura CID:** 4 escenarios principales por cada pilar (Confidencialidad, Integridad y Disponibilidad).
- **Alcance técnico:** Infraestructura de la sede principal **Buenaventura** desplegada y verificada en VirtualBox 7.2.22 (8 VMs base + 1 cliente de laboratorio). Las sedes de **Cali** y **Guapi** se contemplan como diseño lógico de expansión futura.

---

## 1. Objetivo

Identificar las principales amenazas y vulnerabilidades que pueden afectar los activos críticos de la infraestructura NEXUS, estableciendo su impacto sobre la confidencialidad, integridad y disponibilidad de la información y de los servicios.

La matriz relaciona cada escenario con los controles de seguridad implementados, las historias de usuario correspondientes y las pruebas reales que verifican su funcionamiento.

---

## 2. Matriz de Amenazas y Vulnerabilidades

| ID | Activo afectado | Amenaza | Vulnerabilidad | Impacto potencial | Pilar CID principal | Control de seguridad | Prueba de verificación |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **AV-01** | Base de datos MySQL (`CID-SRV1` / `CID-SRV2` / `ACT-05`) | Acceso no autorizado desde la red interna. | Segmentación insuficiente entre las VLAN o reglas de firewall demasiado permisivas. | Un usuario de la red corporativa de Buenaventura (`10.0.10.0/24`) podría consultar o extraer directamente registros de **MySQL 9.7.4** (`10.0.20.5:3306`). | **C** | Segmentación mediante 4 VLANs 802.1Q, reglas de firewall **Default-Deny** en pfSense CE 2.7.2 y autorización explícita únicamente para los flujos necesarios. (`HU-01`) | Intentar conectar al puerto TCP `3306` desde el cliente de pruebas en VLAN 10 (`10.0.10.20`). La conexión debe ser bloqueada (`DROP`/timeout) y registrada por el firewall. |
| **AV-02** | Túnel de acceso remoto VPN (`ACT-03`, `CID-FW1`) | Interceptación de tráfico o ataque de intermediario (MITM). | Transmisión de información administrativa sin un túnel cifrado o con parámetros criptográficos débiles. | Un atacante ubicado en la red externa o de tránsito podría capturar credenciales, comandos o tráfico administrativo hacia la red interna. | **C** | **OpenVPN** (UDP `1194`, pool `10.0.50.0/24`) con cifrado `AES-256-GCM`, protección `tls-crypt` y certificados de CA interna. *(Para futuras sedes Cali/Guapi se proyectan túneles Site-to-Site IPsec/WireGuard).* (`HU-10`) | Capturar el tráfico en la interfaz WAN con `tcpdump`/Wireshark y verificar que los datos circulen encapsulados y cifrados por UDP `1194`, sin exponer contenido en texto plano. |
| **AV-03** | Consolas administrativas de los firewalls (`CID-FW1`, `CID-FW2` / `ACT-01`) | Compromiso de credenciales administrativas. | Acceso administrativo desde redes de usuarios, ausencia de autenticación multifactor o permisos excesivos. | Un atacante podría acceder a la administración del firewall, modificar reglas, alterar rutas o comprometer la seguridad perimetral. | **C** | Segmentación de la red de administración en **VLAN 40** (`10.0.40.0/24`), principio de mínimo privilegio, SSH con llave Ed25519 (puerto `2222`) y acceso remoto exclusivo mediante **OpenVPN + FreeRADIUS + TOTP**. (`HU-09`) | Intentar acceder a la consola administrativa desde VLAN 10 y comprobar su rechazo. Intentar conectar por OpenVPN sin código OTP y verificar el rechazo (`Access-Reject`) en FreeRADIUS. |
| **AV-04** | Portal web corporativo (`CID-WEB1`, `CID-WEB2` / `ACT-04`) | Interceptación de sesiones web. | Uso de HTTP sin cifrado, certificados inválidos o configuración TLS inadecuada. | Un atacante podría interceptar sesiones o información intercambiada entre los clientes y el portal web en la VIP `10.0.30.10`, comprometiendo la confidencialidad. | **C** | **HTTPS con TLS 1.2/1.3** en Nginx, redirección automática de HTTP a HTTPS y certificados emitidos por una CA interna confiable para los clientes del laboratorio. (`HU-10`) | Acceder al portal mediante HTTP y verificar la redirección a HTTPS. Comprobar la conexión cifrada mediante `openssl s_client -connect 10.0.30.10:443 -tls1_3`. |
| **AV-05** | Archivos de configuración críticos y repositorio (`ACT-09`) | Modificación no autorizada de configuraciones. | Ausencia de monitoreo de integridad en archivos críticos o falta de control de versiones. | Una modificación accidental o maliciosa podría alterar parámetros de seguridad (por ejemplo en SSH o firewall), abrir puertos o perder trazabilidad del cambio. | **I** | **AIDE 0.19.3 (FIM)** supervisando 588 entradas mediante hashes `SHA-256`, auditoría de kernel con **`auditd`** y control de versiones en Git (sin secretos). (`HU-03`, `HU-12`) | Modificar de forma controlada `/etc/ssh/sshd_config`, ejecutar `sudo aide --check` para confirmar la detección de la alteración y usar `ausearch` para identificar el UID y proceso responsable. |
| **AV-06** | Registros de eventos y auditoría (`CID-MGMT` / `ACT-08`) | Eliminación o alteración de registros y pérdida de trazabilidad temporal. | Almacenamiento exclusivo de logs en los equipos de origen, controles insuficientes de acceso o relojes desincronizados. | Un intruso podría borrar logs locales o provocar desfases horarios que dificulten reconstruir incidentes y correlacionar eventos. | **I** | Centralización de registros mediante **`rsyslog`** (puerto `514` en `CID-MGMT`, `10.0.40.5`) y sincronización horaria con **`Chrony` (NTP Stratum 3)**. (`HU-11`) | Generar eventos en `CID-FW1`, `SRV1` y `WEB1`, verificar su recepción en `/var/log/cid-central/` y confirmar con `chronyc tracking` que la desviación horaria sea menor a `5 ms` (o dentro del umbral de correlación). |
| **AV-07** | Resolución interna de nombres DNS (`BIND 9.20.24` y `AdGuard Home` / `ACT-10`) | Envenenamiento o alteración de zonas DNS internas. | Transferencias de zona sin autenticación (`AXFR` abierto) o ausencia de filtrado DNS. | Un atacante podría redirigir clientes hacia servidores falsos, suplantando servicios internos o facilitando phishing y robo de credenciales. | **I** | **BIND 9.20.24** primario (`SRV1`) y secundario (`SRV2`) con transferencia de zona restringida mediante **TSIG**, además de filtrado DNS con **AdGuard Home** en `CID-MGMT` (`10.0.40.5`). (`HU-10`, `HU-13`) | Intentar una transferencia de zona no autorizada (`dig axfr`) desde un host no permitido y comprobar el rechazo. Verificar que `SRV2` mantenga los mismos seriales de zona que `SRV1`. |
| **AV-08** | Base de datos MySQL y su réplica (`CID-SRV1` / `CID-SRV2` / `ACT-05`) | Corrupción silenciosa o desactualización de la réplica. | Replicación sin supervisión de estado, retraso de sincronización o ausencia de verificaciones de consistencia. | Después de una falla del servidor principal, la réplica podría contener información desactualizada o inconsistente, afectando la integridad de los registros. | **I** | Replicación **MySQL 9.7.4 con GTID y TLS 1.2/1.3** (`require_secure_transport = ON`), verificación periódica con `CHECKSUM TABLE` y `read_only` / `super_read_only` en la réplica. (`HU-10`, `HU-13`) | Revisar `SHOW REPLICA STATUS` (IO/SQL `Yes`, lag `0`, errores `0`), insertar datos de prueba y confirmar que `CHECKSUM TABLE` arroje el mismo hash en `SRV1` y `SRV2`. |
| **AV-09** | Portal web y nodos de servicio (`CID-WEB1`, `CID-WEB2` / `ACT-04`) | Interrupción del portal por falla de un servidor web. | Dependencia de un único nodo o configuración incorrecta del mecanismo de alta disponibilidad. | La caída de un nodo web dejaría fuera de línea el portal corporativo y afectaría el acceso de los usuarios. | **D** | Dos nodos web (`CID-WEB1` `10.0.30.5` y `CID-WEB2` `10.0.30.6`) con **Nginx + Keepalived (VRRP id 30)** compartiendo la VIP **`10.0.30.10`** y contenido común vía **NFSv4.2**. (`HU-04`) | Mantener peticiones HTTP hacia `10.0.30.10`, detener `keepalived`/Nginx en `WEB1` y verificar que `WEB2` asuma la VIP manteniendo continuidad (`66/66 HTTP 200`, conmutación en `1,59 s`). |
| **AV-10** | Infraestructura perimetral de Buenaventura (`CID-FW1`, `CID-FW2` / `ACT-01`) | Falla del firewall principal. | Dependencia de un único firewall operativo o errores en la sincronización de estados y configuración. | La falla de `CID-FW1` podría interrumpir la conectividad entre VLANs, el servicio DHCP y la salida perimetral. | **D** | Clúster activo-pasivo **pfSense CE 2.7.2** con **CARP** para VIPs, **`pfsync`** para estados de sesión y **`XMLRPC`** sobre la red dedicada `SYNC` (`10.0.99.0/24`), más **Kea DHCP HA**. (`HU-01`) | Simular la caída de `CID-FW1` y verificar que `CID-FW2` asuma el rol `MASTER` y las 5 VIPs CARP en ~1 segundo, preservando leases DHCP y conectividad. |
| **AV-11** | Sistema de almacenamiento y respaldos (`TrueNAS SCALE` / `ACT-07`) | Falla física de discos o pérdida de información por ransomware. | Almacenamiento sin tolerancia a fallos, ausencia de respaldos cifrados o falta de pruebas de restauración. | La organización podría perder datos históricos, archivos web compartidos y respaldos necesarios para recuperar los servicios. | **D** | **TrueNAS SCALE (`10.0.20.7`)** con **ZFS RAIDZ2** (4 discos + spare), snapshots de solo lectura, `scrub` sin errores y pipeline de respaldos **`mysqldump → gzip → SHA-256 → age`** (estrategia 3-2-1-1-0). (`HU-02`) | Verificar `zpool status pool-cid` (`ONLINE`, sin errores), validar el hash `SHA-256`, descifrar con `age` y restaurar la base de datos en un esquema de prueba comprobando integridad, RTO y RPO. |
| **AV-12** | Servicios DHCP/DNS (`ACT-10`) y monitoreo (`CID-MGMT` / `ACT-08`) | Interrupción de servicios críticos o agotamiento de recursos sin detección oportuna. | Dependencia de servicios centrales, falta de redundancia o ausencia de alertas automatizadas. | Una caída de DHCP impediría asignar IPs; una falla de DNS impediría resolver nombres internos y sin monitoreo el incidente pasaría inadvertido. | **D** | Monitoreo activo con **Nagios Core 4.4.6** (8 hosts y 39 servicios) con alertas por correo SMTP TLS (`Postfix`), **Kea DHCP HA** en pfSense y **BIND 9.20.24** redundante (`SRV1`/`SRV2`). (`HU-13`) | Detener temporalmente BIND en `SRV1` y comprobar que `SRV2` continúe respondiendo a AdGuard Home. Verificar en la consola de Nagios el cambio de estado y el envío de alerta. |

---

## 3. Distribución de Escenarios por Pilar CID

| Pilar | Escenarios principales | Cantidad |
| :--- | :--- | :---: |
| **Confidencialidad (C)** | `AV-01`, `AV-02`, `AV-03`, `AV-04` | 4 |
| **Integridad (I)** | `AV-05`, `AV-06`, `AV-07`, `AV-08` | 4 |
| **Disponibilidad (D)** | `AV-09`, `AV-10`, `AV-11`, `AV-12` | 4 |
| **Total** | **`AV-01` a `AV-12`** | **12** |

---

## 4. Relación con los Activos Críticos (Laboratorio Real)

- **`ACT-01`:** Firewalls perimetrales de Buenaventura (`CID-FW1`, `CID-FW2` — pfSense CE 2.7.2 CARP).
- **`ACT-02`:** Diseño lógico de firewalls para sedes futuras Cali y Guapi.
- **`ACT-03`:** Acceso remoto seguro **OpenVPN + FreeRADIUS + TOTP** (`10.0.50.0/24`).
- **`ACT-04`:** Servidores web del portal en DMZ (`CID-WEB1` `.5`, `CID-WEB2` `.6`, VIP `10.0.30.10` — Nginx + Keepalived).
- **`ACT-05`:** Base de datos **MySQL 9.7.4** con replicación GTID/TLS (`CID-SRV1` `.5`, `CID-SRV2` `.6`).
- **`ACT-06`:** Servicio de notificaciones SMTP TLS (`Postfix` en `CID-MGMT`).
- **`ACT-07`:** Almacenamiento y respaldos **TrueNAS SCALE** (`10.0.20.7` — ZFS RAIDZ2 + NFSv4.2 + cifrado `age`).
- **`ACT-08`:** Plataforma de gestión, monitoreo y auditoría **`CID-MGMT`** (`10.0.40.5` — Nagios Core 4.4.6, `rsyslog`, `AIDE`, `auditd`, `Chrony`).
- **`ACT-09`:** Repositorio Git (`Univalle-Nexus`) y archivos de configuración críticos.
- **`ACT-10`:** Servicios DNS (**BIND 9.20.24** + **AdGuard Home**) y **Kea DHCP HA**.
- **`ACT-11`:** Estación cliente de pruebas en VLAN 10 (`10.0.10.20`).

---

## 5. Consideraciones Técnicas

1. **CARP, `pfsync` y `XMLRPC` cumplen funciones diferentes:** CARP gestiona las VIPs; `pfsync` sincroniza los estados de conexión; `XMLRPC` sincroniza la configuración entre `CID-FW1` y `CID-FW2`.
2. **RAIDZ2, snapshots y estrategia 3-2-1-1-0 no son equivalentes:** RAIDZ2 da tolerancia a fallo de discos; los snapshots recuperan estados anteriores; 3-2-1-1-0 exige copias independientes, cifradas y verificadas sin errores.
3. **TLS protege la información en tránsito:** No sustituye el cifrado en reposo (por eso los respaldos se cifran con `age` y los datasets de TrueNAS con `AES-256-GCM`).
4. **AIDE (FIM), `auditd` y Git son complementarios:** AIDE detecta cambios mediante hashes `SHA-256`; `auditd` identifica qué proceso y UID realizó el cambio; Git conserva el historial de versiones autorizadas.
5. **Chrony (NTP) y `rsyslog` cumplen funciones distintas:** Chrony mantiene la sincronización horaria; `rsyslog` centraliza los registros para auditoría.
6. **La replicación MySQL GTID no sustituye los respaldos:** Cualquier borrado o corrupción lógica se replica automáticamente; por ello se requieren backups independientes y pruebas de restauración.
7. **Transparencia de límites del laboratorio:** TrueNAS aún no envía logs al colector central `rsyslog` y la estrategia 3-2-1-1-0 requiere incorporar una copia externa/offline fuera del host único de laboratorio en un despliegue productivo.

---

## 6. Resultado Esperado

La matriz proporciona una visión actualizada y fiel al laboratorio desplegado en el proyecto **NEXUS**, permitiendo la trazabilidad directa entre activos reales, amenazas, vulnerabilidades, controles técnicos (`C1`–`D4`) y evidencias de auditoría.
