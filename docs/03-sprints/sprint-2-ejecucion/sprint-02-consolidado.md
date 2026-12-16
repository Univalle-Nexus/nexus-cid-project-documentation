# Sprint 2 — Cierre de ejecución y estado de historias

**Proyecto:** NEXUS — Red corporativa descentralizada con enfoque CID

**Milestone:** [Sprint 2 - Ejecución](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/milestone/2)

**Iteración:** Sprint 2 — Ejecución e infraestructura base

**Corte técnico utilizado:** 15 de diciembre de 2026
**Fuente técnica:** Memoria técnica integral final, versión 3.0, con corte al 15 de diciembre de 2026.

> **Criterio de estado:** `DONE` significa que la historia cuenta con implementación y pruebas demostradas dentro del alcance documentado. `PARCIAL — NO DONE` significa que hay trabajo demostrado, pero todavía falta al menos un criterio de aceptación de la historia. Las limitaciones y alertas se conservan explícitas; no se convierten en cumplimiento total.

## 1. Alcance comprometido

El alcance de cierre del Sprint 2 comprende las **9 historias de usuario** registradas en el milestone. Su estado de ejecución se determina con los resultados y pruebas de la memoria técnica final; no se infiere a partir del estado administrativo de los issues.

| Issue | Historia | Estado Sprint 2 | Evidencia y resultado |
|---|---|---|---|
| [HU-01 #1](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/1) | Segmentación de la red corporativa | **DONE** | Control C1: política de denegación predeterminada; flujos permitidos probados; intento VLAN 10 → MySQL bloqueado y registrado por la regla de firewall. |
| [HU-02 #2](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/2) | Recuperación de respaldos | **PARCIAL — NO DONE** | Control C7: restauración ZFS en clon de solo lectura con SHA-256 idéntico; RTO técnico 72 s y RPO observado 1162 s. No hay copia remota/offline ni recuperación integral del entorno demostrada. |
| [HU-03 #3](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/3) | Detectar modificaciones en archivos críticos | **DONE** | Control C5: AIDE en CID-MGMT con 588 entradas, `rc=0` y alerta investigada/cerrada; alcance limitado a ese nodo. |
| [HU-04 #4](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/4) | Alta disponibilidad del portal | **DONE** | Control C8: transferencia de VIP en 1,59 s; 66/66 respuestas HTTP 200; hueco máximo 1,40 s. |
| [HU-09 #9](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/9) | Mínimo privilegio y accesos administrativos | **PARCIAL — NO DONE** | Control C3: reglas de administración desde VLAN 40 hacia FW1/FW2 implementadas. Falta TOTP reciente, auditoría global de exclusividad y MFA para SSH/GUI. |
| [HU-10 #10](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/10) | Cifrado de comunicaciones y datos | **PARCIAL — NO DONE** | Control C2: TLS en portal y MySQL, VPN/SSH/correo protegidos y cifrado selectivo de respaldos/datasets; NFS, rsyslog, discos virtuales y otros datasets siguen sin cifrar o sin evidencia. |
| [HU-11 #11](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/11) | Integridad de registros y sincronización horaria | **DONE** | Control C6: seis orígenes en rsyslog, correlación menor a 1 s y NTP verificado en nodos Linux, firewalls y TrueNAS. |
| [HU-12 #12](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/12) | Control de versiones de configuraciones | **PARCIAL — NO DONE** | Hay registro de cambios y trazabilidad documental, pero falta demostrar la recuperación de una versión anterior y completar la relación de cada revisión con sus evidencias. |
| [HU-13 #13](https://github.com/Univalle-Nexus/nexus-cid-project-documentation/issues/13) | Monitoreo y continuidad | **DONE, CON ALERTAS ABIERTAS** | Control C11: Nagios con 8 hosts, 39 servicios y 190 comandos; notificación probada. WEB2 HTTPS permanece en WARNING y WEB2 NFS en CRITICAL, visibles para seguimiento. |

**Resultado del Sprint:** 5 historias listas para cierre (`HU-01`, `HU-03`, `HU-04`, `HU-11`, `HU-13`) y 4 historias parciales que no deben marcarse como terminadas (`HU-02`, `HU-09`, `HU-10`, `HU-12`). Las brechas parciales se trasladan como trabajo pendiente, no como historias completadas.

## 2. Resultado del objetivo del Sprint

El objetivo de ejecutar y validar la infraestructura base se alcanzó en las historias clasificadas como `DONE`, dentro del alcance de sus pruebas. No se declara cerrado el Sprint completo en términos de las nueve historias porque cuatro conservan criterios pendientes. Una historia solo puede pasar a `DONE` cuando su requisito implementado tiene una prueba y evidencia vinculadas; una limitación fuera del criterio validado debe seguir documentada.

## 3. Criterios de cierre por historia

### HU-01 — Segmentación

- [x] Segmentación implementada y política de denegación predeterminada aplicada.
- [x] Flujos autorizados definidos y probados entre las VLAN del alcance.
- [x] Acceso desde VLAN 10 a MySQL bloqueado; regla y contadores de firewall identificados.
- [x] Servicios DNS y portal verificados dentro de los flujos probados.

**Cierre:** `DONE` para los flujos y pruebas documentados. No implica que se hayan probado todos los flujos posibles.

### HU-02 — Recuperación de respaldos

- [x] Snapshot ZFS disponible y restauración ejecutada en un clon de solo lectura.
- [x] SHA-256 del archivo restaurado coincide con el original.
- [x] RTO técnico de 72 s y RPO observado de 1162 s documentados para esa restauración.
- [x] Respaldo lógico de MySQL con gzip, SHA-256 y age; restauración de prueba con 18 filas verificada.
- [ ] Copia remota y copia offline disponibles; estrategia 3-2-1-1-0 completa.
- [ ] Recuperación integral del entorno/hipervisor y RTO operativo demostrados.
- [ ] Verificación periódica automatizada de restauración implementada.

**Cierre:** `PARCIAL — NO DONE`. Los tiempos citados aplican a la restauración ZFS probada; no representan RTO/RPO de MySQL ni recuperación integral.

### HU-03 — Integridad de archivos críticos

- [x] AIDE 0.19.3 operativo en CID-MGMT con 588 entradas y estado `rc=0`.
- [x] Alerta de cambio en AdGuardHome investigada y cerrada mediante actualización autorizada de la línea base.
- [x] Estado y evidencia de integridad documentados.
- [ ] Extender el alcance de AIDE a otros nodos, si se requiere cobertura más allá de CID-MGMT.

**Cierre:** `DONE` en CID-MGMT. No afirmar cobertura de integridad para todos los nodos.

### HU-04 — Alta disponibilidad del portal

- [x] Nginx y Keepalived/VRRP configurados en WEB1/WEB2; VIP operativa.
- [x] Conmutación controlada ejecutada y transferencia de VIP medida en 1,59 s.
- [x] 66/66 respuestas HTTP 200 observadas; hueco máximo de 1,40 s.
- [x] Retorno por preempción observado en aproximadamente 4,1 s.

**Cierre:** `DONE` según la prueba documentada. La arquitectura es activo-pasivo y depende del almacenamiento NFS compartido.

### HU-09 — Accesos administrativos

- [x] Reglas de administración desde VLAN 40 hacia FW1/FW2 implementadas para HTTPS y SSH.
- [x] Acceso HTTPS desde VLAN 40 comprobado; accesos desde el origen de prueba no autorizado dieron timeout.
- [x] Evidencia histórica de autenticación OpenVPN con TOTP del 9-dic-2026.
- [ ] Inicio de sesión TOTP reciente repetido y registrado.
- [ ] Auditoría global de exclusividad de cuentas administrativas completada.
- [ ] MFA extendido a SSH/GUI; VPN/MFA redundante en FW2.

**Cierre:** `PARCIAL — NO DONE`. La evidencia histórica de TOTP no sustituye una validación reciente; la regla de acceso implementada no completa por sí sola el mínimo privilegio global.

### HU-10 — Cifrado

- [x] TLS del portal verificado con CA interna y SAN correctos; redirección HTTP a HTTPS.
- [x] MySQL exige transporte seguro y verifica identidad del certificado.
- [x] VPN OpenVPN, SSH y transporte de correo de alertas usan canales protegidos.
- [x] Respaldo lógico de MySQL cifrado con age; datasets `backups`, `expedientes` y `materiales` cifrados con AES-256-GCM.
- [ ] Cifrar NFS y rsyslog en tránsito, discos virtuales y datasets web/svc en reposo.
- [ ] Completar y probar la distribución de confianza de la CA a todos los clientes necesarios.

**Cierre:** `PARCIAL — NO DONE`. El cifrado demostrado es selectivo; no afirmar cobertura global de transporte ni de almacenamiento.

### HU-11 — Logs e integridad temporal

- [x] rsyslog central recibe registros de seis orígenes y los organiza por IP.
- [x] Correlación temporal menor a 1 s demostrada para un evento.
- [x] NTP/chrony verificado en nodos Linux, firewalls y TrueNAS.
- [x] auditd activo con dos reglas; `enabled 1`, `lost 0` y `backlog 0`.
- [ ] Incorporar TrueNAS al colector central y formalizar retención/rotación y protección criptográfica de logs.

**Cierre:** `DONE` para la centralización, sincronización y comprobaciones demostradas. La cobertura de fuentes y la protección/retención de logs siguen siendo mejoras operativas.

### HU-12 — Control de cambios

- [x] Existe historial de cambios y evidencia documental de configuración.
- [ ] Cada cambio vinculado de forma completa con responsable, revisión y evidencia.
- [ ] Secretos excluidos y mecanismo de revisión documentado para todo el alcance.
- [ ] Recuperación de una versión anterior demostrada con comparación verificable.

**Cierre:** `PARCIAL — NO DONE`. Falta la prueba de recuperación y la trazabilidad completa por revisión.

### HU-13 — Monitoreo y continuidad

- [x] Nagios operativo con 8 hosts, 39 servicios y 190 comandos.
- [x] Cinco verificaciones de MySQL en HARD OK; notificación de correo aceptada (`status=sent`).
- [x] Suricata con alertas de prueba y AdGuard Home operativo.
- [x] Alertas de WEB2 HTTPS (WARNING) y WEB2 NFS (CRITICAL) visibles y registradas.

**Cierre:** `DONE` para el alcance de monitoreo y alertamiento demostrado. Las dos alertas y la captura de correo pendiente son seguimiento operativo; se mantienen visibles y no se presentan como resueltas.

## 4. Estimaciones y responsables

Las estimaciones de puntos no están confirmadas de forma trazable en los issues o en la información disponible del Board. Por tanto, no debe presentarse el valor histórico de 31 puntos como compromiso real sin reconciliarlo con GitHub Projects.

Responsables confirmados por GitHub Issues:

- HU-01: `f4hrid`, `theroaddog`, `marorosa`.
- HU-09: `f4hrid`.
- HU-10: `f4hrid`.
- HU-02, HU-03, HU-04, HU-11, HU-12 y HU-13: sin responsable asignado en GitHub.

Los responsables de revisión o ejecución mencionados en documentos históricos pueden conservarse solo como información de planificación, no como asignación vigente.

## 5. Relación entre controles técnicos e historias

La memoria técnica clasifica nueve de los once controles como CONFIRMADOS (C1, C4, C5, C6, C7, C8, C9, C10 y C11) y dos como PARCIALES (C2 y C3). Esta clasificación describe controles, no historias de usuario: por eso HU-02 y HU-09 siguen parciales aunque haya pruebas satisfactorias de restauración y administración, y HU-10 sigue parcial mientras el cifrado sea selectivo. Las historias se cierran con base en todos sus criterios y su alcance, no por el estado aislado de un control.

## 6. Limitaciones que deben aparecer en el informe

- RTO/RPO de MySQL no están formalmente verificados.
- RTO DNS no fue medido.
- No existe réplica remota ni copia offline completa.
- Existe un único hipervisor.
- TOTP reciente no fue revalidado.
- MFA no cubre SSH/GUI y la VPN no es redundante en FW2.
- NFS, rsyslog y algunos discos/datasets no están cifrados.
- Faltan capturas reales de algunos componentes.
- Nagios conserva alertas abiertas en WEB2 HTTPS y NFS.
- No asignar puntos ni responsables individuales que no estén confirmados en el tablero del equipo.

## 7. Entregables del Sprint 2

1. Evidencias técnicas fechadas y verificables.
2. Matriz de trazabilidad entre historia, control, prueba y evidencia.
3. Matriz de cierre de las nueve historias y checklists por historia en este consolidado.
4. Registro de estados parciales y pendientes.
5. Resumen ejecutivo de resultados vigentes.
6. Registro de riesgos aceptados y acciones para el Sprint 3.

## 8. Base técnica y límites del laboratorio

El estado de ejecución se basa en la memoria técnica integral final, versión 3.0, con corte al 15-12-2026. El laboratorio corresponde a una sede simulada; Cali y Guapi forman parte del diseño, pero no se presentan como sedes conectadas en las pruebas.

## 9. Conclusión consolidada

El Sprint 2 deja cinco historias listas para cierre y cuatro parciales. Se demostraron segmentación, integridad de archivos, alta disponibilidad web, registros y sincronización horaria, y monitoreo dentro de sus alcances documentados. La restauración de respaldos, el mínimo privilegio administrativo, el cifrado integral y la recuperación de versiones requieren completar criterios antes de marcarlos como terminados.

**Listas para cierre (`DONE`):**

- HU-01 — Segmentación.
- HU-03 — Integridad de archivos.
- HU-04 — Alta disponibilidad del portal.
- HU-11 — Registros y sincronización horaria.
- HU-13 — Monitoreo y continuidad, con alertas abiertas registradas.

**No listas para cierre (`PARCIAL — NO DONE`):**

- HU-02 — Recuperación de respaldos.
- HU-09 — Accesos administrativos.
- HU-10 — Cifrado.
- HU-12 — Control de versiones de configuraciones.

Las estimaciones y asignaciones individuales no se consignan como compromiso porque no están verificadas en la fuente técnica consultada; deben mantenerse en el tablero del equipo.
