# Matriz de Amenazas y Vulnerabilidades — NEXUS

* **Issue vinculado:** `HU-16`
* **Milestone:** `Sprint 1 - Planeación`
* **Cobertura CID:** 4 escenarios principales por cada pilar (Confidencialidad, Integridad y Disponibilidad).

---

## 1. Objetivo

Identificar las principales amenazas y vulnerabilidades que pueden afectar los activos críticos de la infraestructura NEXUS, estableciendo su impacto sobre la confidencialidad, integridad y disponibilidad de la información y de los servicios.

La matriz relaciona cada escenario con los controles de seguridad definidos, las historias de usuario correspondientes y las pruebas que permiten verificar su funcionamiento.

---

## 2. Matriz de Amenazas y Vulnerabilidades

| ID | Activo afectado | Amenaza | Vulnerabilidad | Impacto potencial | Pilar CID principal | Control de seguridad | Prueba de verificación |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **AV-01** | Base de datos de facturación (`BV-SRV02` / `ACT-05`) | Acceso no autorizado desde la red interna. | Segmentación insuficiente entre las VLAN o reglas de firewall demasiado permisivas. | Un usuario de la red corporativa de Buenaventura (`10.0.10.0/24`) o Cali (`10.20.10.0/24`) podría consultar o extraer directamente registros financieros de PostgreSQL (`10.0.20.20:5432`). | **C** | Segmentación mediante VLAN, reglas de firewall con política de denegación por defecto y autorización explícita de los flujos necesarios. (`HU-01`) | Intentar establecer una conexión al puerto TCP `5432` desde `BV-CLI01` y `CA-CLI01`. Las conexiones no autorizadas deben ser bloqueadas y registradas por el firewall. |
| **AV-02** | Túneles VPN entre sedes (`ACT-03`, `BV-FW01`, `CA-FW01` y `GU-FW01`) | Interceptación de tráfico o ataque de intermediario (MITM). | Transmisión de información entre sedes sin un túnel cifrado o con una configuración criptográfica inadecuada. | Un atacante ubicado en la red de tránsito podría intentar capturar credenciales, facturas u otra información intercambiada entre Buenaventura, Cali y Guapi. | **C** | Túneles WireGuard con cifrado `ChaCha20-Poly1305`, utilizando las redes `10.255.1.0/30` para Buenaventura-Cali y `10.255.2.0/30` para Buenaventura-Guapi. (`HU-10`) | Capturar el tráfico de la interfaz WAN mediante Wireshark y verificar que el intercambio entre sedes circule encapsulado en paquetes UDP cifrados, sin exponer el contenido de las aplicaciones. Complementar con la verificación del estado de los handshakes y las rutas permitidas. |
| **AV-03** | Consolas administrativas de los firewalls (`BV-FW01`, `BV-FW02` / `ACT-01`) | Compromiso de credenciales administrativas. | Acceso administrativo desde redes de usuarios, ausencia de autenticación multifactor o permisos excesivos. | Un atacante podría obtener acceso a la administración del firewall, modificar reglas, alterar rutas o comprometer la seguridad perimetral. | **C** | Segmentación de la red de administración en VLAN 40 (`10.0.40.0/24`), principio de mínimo privilegio y acceso administrativo remoto mediante VPN con MFA. (`HU-09`, `HU-18`) | Intentar acceder a la consola administrativa desde VLAN 10 y verificar que el acceso sea rechazado. Posteriormente, comprobar que el acceso autorizado requiera autenticación multifactor mediante TOTP. |
| **AV-04** | Portal web de clientes (`BV-SRV01` / `ACT-04`) | Interceptación de sesiones web. | Uso de HTTP sin cifrado, certificados inválidos o configuración TLS inadecuada. | Un atacante podría interceptar sesiones o información intercambiada entre los clientes y el portal de facturación, comprometiendo la confidencialidad de los datos. | **C** | HTTPS con TLS 1.3 y certificados emitidos por una autoridad certificadora confiable para los clientes del servicio. Si el portal es de acceso público, debe utilizarse una CA reconocida públicamente; una CA interna requiere que los clientes confíen previamente en ella. (`HU-10`) | Acceder al portal mediante HTTP y verificar la redirección a HTTPS. Comprobar la validez del certificado, su cadena de confianza, el nombre del dominio (SAN) y su vigencia. |
| **AV-05** | Archivos de configuración y código (`ACT-09`) | Modificación no autorizada de configuraciones. | Ausencia de monitoreo de integridad en archivos críticos o falta de control de versiones. | Una modificación accidental o maliciosa podría alterar parámetros de seguridad, abrir puertos o modificar configuraciones sin que exista trazabilidad suficiente del cambio. | **I** | Wazuh File Integrity Monitoring (FIM) para supervisar archivos críticos y Git para mantener el historial de versiones, revisiones y cambios autorizados. (`HU-03`, `HU-12`) | Modificar de forma controlada un archivo supervisado y verificar que Wazuh genere una alerta con la ruta y los detalles del cambio. Comparar la modificación con el historial de Git para identificar si corresponde a un cambio registrado y autorizado. |
| **AV-06** | Registros de eventos y auditoría (`BV-MON01` / `ACT-08`) | Eliminación o alteración de registros y pérdida de trazabilidad temporal. | Almacenamiento exclusivo de logs en los equipos de origen, controles insuficientes de acceso al repositorio central o relojes desincronizados. | Un intruso podría eliminar registros locales o provocar diferencias temporales que dificulten reconstruir los eventos y determinar el origen de un incidente. | **I** | Centralización de registros mediante Syslog, protección del acceso y almacenamiento de logs, y sincronización horaria mediante NTP. (`HU-11`) | Generar eventos de prueba en `BV-FW01` y `CA-FW01`, verificar su recepción en `BV-MON01` y comparar sus marcas de tiempo. Comprobar que la desviación entre los equipos permanezca dentro del umbral establecido de `100 ms`. |
| **AV-07** | Servicio de correo corporativo (`BV-MAIL` / `ACT-06`) | Suplantación del dominio corporativo y envío de correos fraudulentos. | Ausencia o configuración incorrecta de mecanismos de autenticación del dominio remitente. | Un atacante podría enviar mensajes que aparenten proceder de la organización, engañando a los usuarios para que entreguen credenciales o procesen facturas fraudulentas. | **I** | Configuración de SPF, DKIM y DMARC para validar el origen y la autenticidad de los mensajes. TLS protege el transporte del correo, pero no reemplaza los mecanismos de autenticación del dominio. (`HU-10`) | Enviar mensajes de prueba y revisar sus encabezados para verificar los resultados SPF, DKIM y DMARC. Comprobar que los mensajes que incumplan la política definida reciban el tratamiento correspondiente. |
| **AV-08** | Base de datos de facturación y réplica PostgreSQL (`BV-SRV02` / `ACT-05`) | Corrupción silenciosa o desactualización de la réplica. | Replicación sin supervisión suficiente del estado, retraso de sincronización o ausencia de verificaciones de consistencia de los datos. | Después de una falla del servidor principal, la réplica podría contener información desactualizada o inconsistente, afectando la integridad de los registros de facturación. | **I** | Replicación PostgreSQL supervisada, verificación del retraso de replicación y procedimientos de continuidad y promoción controlada de la réplica. La replicación complementa, pero no sustituye, las copias de seguridad. (`HU-13`) | Verificar el estado de la replicación y el retraso entre nodos. Registrar una transacción de prueba, comprobar su recepción en la réplica y validar la consistencia de los registros después de una promoción controlada. |
| **AV-09** | Portal web y nodos de servicio (`BV-SRV01` / `ACT-04`) | Interrupción del portal por falla de un servidor web. | Dependencia de un único nodo o configuración incorrecta del mecanismo de alta disponibilidad. | La caída del servidor web podría dejar sin acceso al portal de clientes y afectar la consulta y gestión de facturas. | **D** | Dos nodos web, `WEB1` y `WEB2`, con Nginx y alta disponibilidad mediante Keepalived, utilizando la dirección virtual `10.0.30.100` en la VLAN 30. (`HU-04`) | Mantener solicitudes HTTP hacia la dirección virtual `10.0.30.100`, detener el nodo activo y verificar que el nodo de respaldo asuma la dirección virtual y continúe atendiendo las solicitudes. |
| **AV-10** | Infraestructura perimetral de Buenaventura (`BV-FW01` y `BV-FW02` / `ACT-01`) | Falla del firewall principal. | Dependencia de un único firewall operativo o configuración incorrecta de los mecanismos de alta disponibilidad y sincronización. | La falla del firewall principal podría interrumpir la salida a Internet, la comunicación entre VLAN y los túneles VPN con Cali y Guapi. | **D** | Alta disponibilidad mediante CARP para la conmutación de direcciones virtuales, `pfsync` para sincronizar estados de conexión y `XMLRPC` para sincronizar configuraciones entre los firewalls. (`HU-19`, `HU-22`) | Simular la caída de `BV-FW01` y verificar que `BV-FW02` asuma el rol principal y las direcciones virtuales correspondientes. Comprobar la continuidad de conectividad, la sincronización de estados mediante `pfsync`, la sincronización de configuración mediante `XMLRPC` y el retorno controlado al estado normal. |
| **AV-11** | Sistema de almacenamiento y copias de seguridad (`BV-NAS01` / `ACT-07`) | Falla física de discos o pérdida de información por ransomware. | Almacenamiento sin tolerancia suficiente a fallos, ausencia de copias de seguridad independientes o falta de pruebas de restauración. | La organización podría perder información histórica, archivos de configuración y respaldos necesarios para recuperar sus servicios. | **D** | TrueNAS con RAIDZ2 para tolerancia a fallos de discos, checksums ZFS y tareas de scrub para verificar la integridad del almacenamiento. Complementariamente, snapshots para recuperación a puntos anteriores y estrategia de respaldo 3-2-1 con copias independientes. (`HU-02`, `HU-23`) | Simular una condición controlada de degradación del pool y verificar su estado y capacidad de recuperación. Ejecutar un scrub y realizar una restauración de respaldo, comprobando la integridad de los archivos mediante `SHA-256` y verificando los objetivos RTO y RPO definidos. |
| **AV-12** | Servicios de red DHCP y DNS (`ACT-10`) y plataforma de monitoreo (`BV-MON01` / `ACT-08`) | Interrupción de servicios de red o agotamiento de recursos sin detección oportuna. | Dependencia de servicios centrales, falta de redundancia o ausencia de alertas ante fallas y agotamiento de recursos. | La interrupción de DHCP podría impedir que los equipos obtengan direcciones IP; una falla de DNS podría impedir la resolución de nombres internos. Si no se detectan oportunamente, las interrupciones podrían prolongarse y afectar la operación de las sedes. | **D** | Monitoreo mediante Zabbix con umbrales y alertas para los servicios críticos. Servicio DHCP Kea en el firewall y servicio DNS interno en `BV-SRV03`, con supervisión de disponibilidad y funcionamiento. (`HU-13`, `HU-20`, `HU-21`) | Detener de forma controlada el servicio DHCP o DNS y verificar por separado su impacto: comprobar la asignación de direcciones IP y la resolución de nombres internos. Confirmar que Zabbix detecte la indisponibilidad y genere la alerta correspondiente. |

---

## 3. Distribución de Escenarios por Pilar CID

Para evitar duplicidades en la cobertura, cada escenario tiene un pilar principal asignado. Algunos controles también aportan protección complementaria a otros pilares.

| Pilar | Escenarios principales | Cantidad |
| :--- | :--- | :---: |
| **Confidencialidad (C)** | `AV-01`, `AV-02`, `AV-03`, `AV-04` | 4 |
| **Integridad (I)** | `AV-05`, `AV-06`, `AV-07`, `AV-08` | 4 |
| **Disponibilidad (D)** | `AV-09`, `AV-10`, `AV-11`, `AV-12` | 4 |
| **Total** | **`AV-01` a `AV-12`** | **12** |

---

## 4. Relación con los Activos Críticos

La matriz se relaciona con los activos identificados en el inventario de NEXUS:

* **`ACT-01`:** Firewalls perimetrales de Buenaventura (`BV-FW01`, `BV-FW02`).
* **`ACT-02`:** Firewalls de las sedes Cali y Guapi (`CA-FW01`, `GU-FW01`).
* **`ACT-03`:** Túneles VPN entre sedes y acceso remoto.
* **`ACT-04`:** Servidores web del portal de clientes (`BV-SRV01`, `WEB1`, `WEB2`).
* **`ACT-05`:** Base de datos PostgreSQL de facturación (`BV-SRV02`).
* **`ACT-06`:** Servicio de correo corporativo (`BV-MAIL`).
* **`ACT-07`:** Sistema de almacenamiento y respaldos (`BV-NAS01`).
* **`ACT-08`:** Plataforma de monitoreo, integridad y auditoría (`BV-MON01`).
* **`ACT-09`:** Repositorio Git y archivos de configuración.
* **`ACT-10`:** Servicios DHCP y DNS (`BV-SRV03`).
* **`ACT-11`:** Estaciones de trabajo de los usuarios.

---

## 5. Consideraciones Técnicas

1. **CARP, pfsync y XMLRPC cumplen funciones diferentes:** CARP administra la conmutación de direcciones virtuales; `pfsync` sincroniza los estados de las conexiones; `XMLRPC` permite sincronizar configuraciones entre los firewalls.
2. **RAIDZ2, snapshots y estrategia 3-2-1 no son equivalentes:** RAIDZ2 proporciona tolerancia a fallos de discos; los snapshots permiten recuperar estados anteriores; 3-2-1 establece una estrategia de copias de seguridad independientes.
3. **TLS protege la información durante el tránsito:** No sustituye el cifrado de datos almacenados ni los controles de acceso a la base de datos.
4. **Wazuh FIM y Git son complementarios:** FIM permite detectar modificaciones en archivos supervisados; Git conserva versiones e historial de cambios. El uso de Git por sí solo no detecta automáticamente cambios realizados directamente en producción.
5. **NTP y Syslog cumplen funciones distintas:** NTP sincroniza los relojes para mantener la coherencia temporal; Syslog centraliza los registros para facilitar su consulta y auditoría.
6. **SPF, DKIM y DMARC protegen la autenticidad del dominio de correo:** TLS protege el canal de transporte, pero no reemplaza estos mecanismos.
7. **La replicación de PostgreSQL no sustituye los respaldos:** Una modificación o corrupción lógica también puede propagarse a la réplica. Por eso se requieren copias de seguridad y pruebas de restauración.
8. **La alta disponibilidad del portal utiliza una dirección virtual:** Los nodos web deben mantener la continuidad del servicio mediante la conmutación de Keepalived, sin asumir que existe balanceo de carga si la arquitectura definida es activo-respaldo.
9. **El monitoreo debe verificar cada servicio por separado:** La disponibilidad de DHCP, DNS y los demás servicios críticos debe comprobarse mediante pruebas específicas y alertas diferenciadas.

---

## 6. Resultado Esperado

La matriz proporciona una visión estructurada de los riesgos técnicos que pueden afectar la infraestructura NEXUS y establece la relación entre los activos, las amenazas, las vulnerabilidades, los controles de seguridad y las pruebas de verificación.

Su propósito es servir como referencia para la gestión de seguridad de la infraestructura, la validación de los controles implementados y la trazabilidad de las historias de usuario relacionadas con la protección de la información y la continuidad de los servicios.
