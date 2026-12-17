# Registro y Matriz de Riesgos — NEXUS

- **Issue vinculado:** `HU-17`
- **Milestone:** `Sprint 1 - Planeación`
- **Metodología:** 10 riesgos (6 técnicos y 4 de gestión), redactados bajo la estructura *Causa – Evento – Consecuencia*. Valoración mediante escala de probabilidad e impacto de 1 a 5.
- **Fórmula:** $\text{Exposición} = \text{Probabilidad (P)} \times \text{Impacto (I)}$

---

## 1. Criterios de Valoración

La valoración de los riesgos se realiza considerando dos dimensiones:

- **Probabilidad (P):** Posibilidad de que ocurra el evento de riesgo (escala 1 a 5).
- **Impacto (I):** Nivel de afectación sobre la confidencialidad, integridad, disponibilidad o cumplimiento de los objetivos del proyecto (escala 1 a 5).

$$\text{Exposición} = P \times I$$

| Exposición | Nivel |
| :---: | :---: |
| **1 – 4** | Bajo |
| **5 – 9** | Moderado |
| **10 – 16** | Alto |
| **17 – 25** | Crítico |

La valoración residual representa la exposición estimada después de aplicar los controles y acciones de tratamiento.

---

## 2. Matriz Maestra de Riesgos (Inherente vs. Residual)

| ID | Tipo | Descripción (Causa – Evento – Consecuencia) | Activo / Proceso | Pilar | Propietario | Disparador | Inherente (P×I) | Nivel | Tratamiento (Acción y Tarea) | Residual (P×I) | Estado |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **R-01** | Técnico | Debido a reglas de firewall excesivamente permisivas entre VLAN, un usuario comprometido en VLAN 10 podría acceder directamente a `CID-SRV1`, provocando la exposición o alteración de datos en **MySQL 9.7.4**. | Base de datos MySQL (`ACT-05`) e infraestructura perimetral (`ACT-01`). | **C / I** | Ricardo Cuero (PO) | Intentos de conexión al puerto TCP `3306` desde VLAN 10 (`10.0.10.0/24`) sin autorización. | `4 × 5 = 20` | **Crítico** | **Mitigar:** Aplicar política **Default-Deny** en pfSense CE 2.7.2, definir una matriz estricta de flujos autorizados entre VLAN y verificar el bloqueo de conexiones no permitidas. (`HU-01`) | `2 × 5 = 10` | En tratamiento |
| **R-02** | Técnico | Debido a fallas de conectividad, bloqueo del puerto UDP `1194` o errores de configuración criptográfica, el túnel **OpenVPN** podría interrumpirse o quedar expuesto, afectando el acceso remoto administrativo seguro hacia la red de gestión. | Túnel remoto OpenVPN (`ACT-03`) y firewall principal (`ACT-01`). | **C / D** | Ricardo Cuero (PO) | Caída del servicio OpenVPN UDP `1194` o fallos de autenticación en FreeRADIUS en `CID-FW1`. | `3 × 5 = 15` | **Alto** | **Mitigar:** Mantener el túnel cifrado con `AES-256-GCM` y `tls-crypt`, restringir su acceso al puerto UDP `1194` y supervisar su estado. *(Para futuras sedes Cali/Guapi se proyectan túneles Site-to-Site IPsec/WireGuard).* (`HU-10`) | `1 × 5 = 5` | En tratamiento |
| **R-03** | Técnico | Debido a una exposición inadecuada de las interfaces administrativas o a ausencia de MFA, un atacante podría obtener credenciales y tomar el control de los firewalls o servidores, comprometiendo la seguridad perimetral. | Firewalls de Buenaventura (`ACT-01`) y `CID-MGMT` (`ACT-08`). | **C / I** | Ricardo Cuero (PO) | Intentos de acceso SSH/WebGUI desde redes distintas a la VLAN 40 (`10.0.40.0/24`) o intentos de conexión VPN sin código TOTP. | `4 × 5 = 20` | **Crítico** | **Mitigar:** Restringir la administración a VLAN 40, exigir **OpenVPN + FreeRADIUS + TOTP** para acceso remoto, usar SSH puerto `2222` con llave Ed25519 y aplicar mínimo privilegio. (`HU-09`) | `2 × 4 = 8` | En tratamiento |
| **R-04** | Técnico | Debido a una falla de servicio o configuración de alta disponibilidad, el nodo web activo (`CID-WEB1`) podría dejar de responder y el nodo de respaldo no asumir la VIP, interrumpiendo el acceso al portal en VLAN 30. | Portal corporativo en DMZ (`ACT-04`). | **D** | José Luis Mosquera (QA) | Ausencia de respuesta HTTP/HTTPS en la VIP **`10.0.30.10`** o fallo de conmutación VRRP entre `CID-WEB1` y `CID-WEB2`. | `3 × 5 = 15` | **Alto** | **Mitigar:** Mantener `CID-WEB1` (`.5`) y `CID-WEB2` (`.6`) con **Nginx + Keepalived (VRRP id 30)** compartiendo la VIP `10.0.30.10` y almacenamiento NFSv4.2 desde TrueNAS. (`HU-04`) | `2 × 3 = 6` | En tratamiento |
| **R-05** | Técnico | Debido a fallas físicas de discos, corrupción de datos o falta de copias independientes/offline, la organización podría perder datos críticos y configuraciones, dificultando o impidiendo la recuperación de servicios. | Almacenamiento TrueNAS (`ACT-07`), MySQL (`ACT-05`) y configuraciones (`ACT-09`). | **I / D** | José Luis Mosquera (QA) | Alertas de degradación en `zpool status pool-cid`, errores en `scrub` o fallos de integridad `SHA-256` al validar respaldos. | `3 × 5 = 15` | **Alto** | **Mitigar:** Utilizar **TrueNAS SCALE (`10.0.20.7`)** con **ZFS RAIDZ2** (4 discos + spare), snapshots de solo lectura, respaldos cifrados con **`age` + `SHA-256`** y pruebas periódicas de restauración (3-2-1-1-0). (`HU-02`, `HU-13`) | `1 × 5 = 5` | En tratamiento |
| **R-06** | Técnico | Debido a modificaciones no autorizadas de archivos críticos o a diferencias horarias entre equipos, los registros de auditoría podrían perder confiabilidad, dificultando la reconstrucción forense de incidentes. | Plataforma `CID-MGMT` (`ACT-08`) y archivos de configuración (`ACT-09`). | **I** | Marilin Montes (SM) | Alerta de **`AIDE`** por alteración en las 588 entradas vigiladas o desviación horaria superior al umbral en `Chrony` (NTP). | `3 × 4 = 12` | **Alto** | **Mitigar:** Centralizar registros con **`rsyslog`** (`10.0.40.5:514`), sincronizar relojes con **`Chrony`**, auditar cambios de kernel con **`auditd`** y supervisar integridad con **`AIDE 0.19.3`**. (`HU-03`, `HU-11`) | `2 × 3 = 6` | En tratamiento |
| **R-07** | Gestión | Debido a cambios no coordinados en el esquema de direccionamiento `10.0.X.0/24` o subredes duplicadas, podrían presentarse conflictos de IP y conectividad en el laboratorio o en futuras sedes (Cali y Guapi). | Arquitectura y topología de red (`ACT-01`, `ACT-02`, `ACT-03`). | **D** | Ricardo Cuero (PO) | Detección de subredes duplicadas, IPs en conflicto o rutas incompatibles durante pruebas de integración. | `4 × 4 = 16` | **Alto** | **Evitar:** Mantener un plan de direccionamiento único documentado en `05-arquitectura-de-red/topologia`, respetar los segmentos de cada VLAN y congelar IPs antes de la sustentación. (`HU-08`) | `1 × 4 = 4` | Mitigado |
| **R-08** | Gestión | Debido a la disponibilidad limitada de memoria RAM o almacenamiento en el equipo anfitrión, la ejecución simultánea de las 8 VMs base + 1 cliente podría degradar el rendimiento del laboratorio durante las demostraciones. | Entorno VirtualBox 7.2.22 y equipos anfitriones. | **D** | José Luis Mosquera (QA) | Uso de memoria RAM superior al `90 %`, lentitud extrema o caídas de VMs durante las pruebas de alta disponibilidad. | `4 × 4 = 16` | **Alto** | **Mitigar:** Utilizar Linux sin interfaz gráfica en servidores, servicios ligeros, discos virtuales dinámicos y encendido modular de las VMs según cada prueba. (`HU-14`) | `2 × 3 = 6` | En tratamiento |
| **R-09** | Gestión | Debido a dependencias entre las actividades de configuración de red, monitoreo y respaldo, las historias de usuario podrían quedar bloqueadas, retrasando la integración y el cierre de entregables. | Gestión del proyecto y tablero Scrumban. | **D** | Marilin Montes (SM) | Historia de usuario bloqueada por más de dos días o acumulación de tareas sin responsable definido. | `3 × 4 = 12` | **Alto** | **Mitigar:** Identificar dependencias desde la planificación, desacoplar pruebas independientes, asignar responsables claros y aplicar límites WIP. (`HU-06`) | `2 × 3 = 6` | En tratamiento |
| **R-10** | Gestión | Debido a prácticas inadecuadas de manejo de información sensible, podrían publicarse accidentalmente contraseñas, llaves privadas (`*.key`), tokens o archivos sin sanitizar en el repositorio GitHub o en evidencias. | Repositorio Git `Univalle-Nexus` y archivos en `09-infra-configs` (`ACT-09`). | **C** | Marilin Montes (SM) | Detección de credenciales, llaves privadas o tokens en commits, archivos `.conf` o capturas compartidas. | `3 × 4 = 12` | **Alto** | **Evitar:** Excluir archivos sensibles mediante `.gitignore`, subir solo configuraciones sanitizadas a `09-infra-configs`, revisar cada commit antes de `git push` y rotar credenciales ante cualquier exposición. (`HU-12`) | `1 × 4 = 4` | Mitigado |

---

## 3. Resumen de Exposición de Riesgos

| Indicador | Cantidad |
| :--- | :---: |
| Riesgos técnicos | 6 |
| Riesgos de gestión | 4 |
| **Total de riesgos identificados** | **10** |
| Riesgos con exposición inherente crítica (`17–25`) | 2 |
| Riesgos con exposición inherente alta (`10–16`) | 8 |
| Riesgos con exposición residual alta (`10–16`) | 1 |
| Riesgos con exposición residual moderada (`5–9`) | 7 |
| Riesgos con exposición residual baja (`1–4`) | 2 |

---

## 4. Relación entre Riesgos y Pilares CID

| Pilar | Riesgos relacionados | Descripción |
| :--- | :---: | :--- |
| **Confidencialidad (C)** | `R-01`, `R-02`, `R-03`, `R-10` | Acceso no autorizado a MySQL, interceptación de tráfico remoto, compromiso de credenciales administrativas y exposición de secretos. |
| **Integridad (I)** | `R-01`, `R-03`, `R-05`, `R-06` | Alteración de registros financieros, configuraciones, respaldos y registros de auditoría. |
| **Disponibilidad (D)** | `R-02`, `R-04`, `R-05`, `R-07`, `R-08`, `R-09` | Interrupción de VPN, portal web, almacenamiento ZFS, conectividad y actividades del proyecto. |

*Nota: Un mismo riesgo puede afectar más de un pilar de seguridad, por lo que la clasificación CID no es excluyente.*

---

## 5. Relación con los Activos y las Historias de Usuario

| Riesgo | Activos principales | Historias de usuario relacionadas |
| :--- | :--- | :---: |
| **R-01** | `ACT-01`, `ACT-05` | `HU-01` |
| **R-02** | `ACT-01`, `ACT-03` | `HU-10` |
| **R-03** | `ACT-01`, `ACT-08` | `HU-09` |
| **R-04** | `ACT-04` | `HU-04` |
| **R-05** | `ACT-05`, `ACT-07`, `ACT-09` | `HU-02`, `HU-13` |
| **R-06** | `ACT-08`, `ACT-09` | `HU-03`, `HU-11` |
| **R-07** | `ACT-01`, `ACT-02`, `ACT-03` | `HU-08` |
| **R-08** | Entorno de laboratorio virtualizado | `HU-14` |
| **R-09** | Gestión del proyecto | `HU-06` |
| **R-10** | `ACT-09` | `HU-12` |

---

## 6. Estrategias de Tratamiento

Los riesgos se gestionan mediante cuatro posibles estrategias:

- **Mitigar:** Implementar controles técnicos u operativos que reduzcan la probabilidad o el impacto.
- **Evitar:** Modificar la planificación o las condiciones del proyecto para eliminar la causa del riesgo.
- **Transferir:** Trasladar parte de las consecuencias a un tercero mediante acuerdos formales.
- **Aceptar:** Reconocer la exposición residual cuando se encuentra dentro de los niveles de tolerancia definidos.

---

## 7. Resultado Esperado

El registro permite identificar, valorar y tratar los riesgos técnicos y de gestión de la infraestructura **NEXUS** con trazabilidad exacta hacia el **Inventario de Activos Críticos (`HU-07`)**, la **Matriz de Amenazas y Vulnerabilidades (`HU-16`)** y los controles verificados en laboratorio.
