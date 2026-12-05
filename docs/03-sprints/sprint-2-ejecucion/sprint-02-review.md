# Sprint 2 — Revisión del Sprint (Sprint Review)
**Iteración:** Sprint 2 — Ejecución e Infraestructura Base  
**Participantes:** Ricardo Cuero (PO), Marilin Montes (SM), José Luis Mosquera (Líder Técnico / QA)  

## 1. Estado de Historias del Sprint 2 (Separación Configurado vs. Demostrado)
| ID GitHub | Historia de Usuario | Responsable | Estado Real | Evidencia Configurada / Probada | Pendiente para Cierre Total (Sprint 3) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **HU-01** | Implementar la segmentación de la red corporativa | Ricardo Cuero | **En revisión / QA** | VLANs `10, 20, 30, 40` activas bajo `10.0.X.0/24`; VIPs CARP `.1`; `DHCP Kea` en `BV-FW01` (`CC-04`, `FO-08` parcial). | Prueba negativa de denegación hacia BD (`AV-01`), failover DHCP en `BV-FW02` y resolución DNS interna completa. |
| **HU-09** | Proteger los accesos administrativos mediante mínimo privilegio | Ricardo Cuero | **Bloqueado** | Segmento `VLAN 40` Gestión (`10.0.40.0/24`) aislado y acceso WebGUI recuperado (`CC-03`). | Completar regla SSH (puerto `2226`) en GUI, configurar VPN + MFA y ejecutar pruebas de rechazo desde `VLAN 10` (`AV-03`). |
| **HU-10** | Proteger las comunicaciones y los datos mediante cifrado | Ricardo Cuero | **En curso** | Subredes punto a punto (`10.255.1.0/30`, `10.255.2.0/30`) y arquitectura TLS definidas. | Levantar túneles `WireGuard` con Cali/Guapi, activar HTTPS/TLS 1.3 en portal y capturar tráfico cifrado en Wireshark (`AV-02`, `AV-04`). |
| **HU-11** | Garantizar la integridad de los registros y la sincronización horaria | Marilin Montes | **Pendiente** | Flujo `FL-08` (`UDP 514, 123`) hacia `BV-MON01` (`10.0.20.40`) diseñado. | Desplegar servidor Syslog centralizado y NTP, y demostrar correlación de eventos < 100 ms (`AV-06`). |
| **HU-12** | Controlar y versionar los cambios de configuración | Marilin Montes | **En revisión / QA** | Repositorio GitHub activo, control de cambios `CC-01`–`CC-06` y restauración en clones validada (`FO-12`). | Regenerar backup XML actualizado post-`CC-05`/`CC-06` y vincular hashes de commit a cada `CC-xx`. |
| **HU-13** | Implementar mecanismos de monitoreo y continuidad | José Luis Mosquera | **En revisión / QA** | Failover CARP ejecutado (`FO-03`, `FO-05`, `FO-10`), `Nginx + Keepalived` configurado y `TrueNAS RAIDZ2` con ZFS scrub (`AV-06`, `AV-12`). | Optimizar pérdida CARP en `FO-10` (actual `3,33 %` vs umbral `≤ 1 %`), configurar alertas `Zabbix` (`AV-12`) y probar failover Web/BD (`AV-08`, `AV-09`). |

## 2. Resumen de Pruebas Técnicas Ejecutadas en el Sprint 2
| Prueba | Historia | Comando / Procedimiento | Umbral | Resultado Obtenido | Estado |
| :--- | :---: | :--- | :---: | :--- | :---: |
| **FO-03** | `HU-13` | Deshabilitar interfaz WAN de `BV-FW01`; observar CARP; restaurar | RTO ≤ 10 s | `BV-FW02` asumió `MASTER` y `BV-FW01` recuperó rol; RTO exacto sin marca temporal. | **Ejecutada con reserva** |
| **FO-04** | `HU-13` | 60 pings continuos durante conmutación CARP inicial | Pérdida ≤ 1 % | 57/60 recibidos (**5 % de pérdida**). | **No cumple** |
| **FO-05** | `HU-13` | Deshabilitar interfaz `OPT2` de `BV-FW01`; observar VIP; restaurar | `DEC-H03` | `BV-FW02` asumió `MASTER` y completó `failback` correctamente. | **Ejecutada con reserva** |
| **FO-08** | `HU-01` | Concesión DHCP y resolución DNS interna | Operativo | `DHCP Kea` entrega IPs en VLANs; nombres internos (`srv1`, `web1`, `cid-nas`) pendientes. | **Parcial** |
| **FO-10** | `HU-13` | `ping -D -n -i 1 -c 60 10.0.20.1` desde `SRV1` con failover `OPT2` | Pérdida ≤ 1 % | 58/60 recibidos (**3,33 % pérdida**), RTT medio `2,801 ms`, máx `6,469 ms`. | **No cumple umbral 1 %** |
| **FO-11** | `HU-12` | Revisión de consistencia NAT, reglas, `pfsync` y `XMLRPC` | Consistente | Configuración sincronizada; transferencia de estados activos en verificación. | **Parcial** |
| **FO-12** | `HU-12` | Restauración de respaldos `config.xml` en VMs clonadas | Restauración fiel | Restauración funcional probada; pendiente exportar XML posterior a `CC-05`/`CC-06`. | **Parcial** |

## 3. Indicadores de Seguimiento del Sprint 2
| Indicador | Resultado Sprint 2 | Interpretación |
| :--- | :---: | :--- |
| **Historias comprometidas** | `6 HUs (31 pts)` | `HU-01`, `HU-09`, `HU-10`, `HU-11`, `HU-12`, `HU-13`. |
| **Estado del tablero al cierre** | `3 en QA | 1 en curso | 1 bloqueada | 1 pendiente` | Infraestructura perimetral y VLANs operativas; pruebas finales y controles de integridad pasan a Sprint 3. |
| **Trabajo bloqueado activo** | `2 bloqueos técnicos` | Regla SSH puerto `2226` (`HU-09`) y definición de parámetros para prueba TCP (`FO-07`). |
| **Cobertura CID demostrada** | `C: Parcial (VLANs) | I: Parcial (Git/ZFS) | D: Parcial (CARP)` | Base técnica desplegada; requiere completar pruebas negativas, FIM, logs y métricas RTO/RPO en Sprint 3. |
