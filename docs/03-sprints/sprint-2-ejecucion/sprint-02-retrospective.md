# Sprint 2 — Retrospectiva del Sprint (Sprint Retrospective)
**Facilitador:** Marilin Montes (SM)  
**Foco:** Corrección de bloqueos técnicos, medición de RTO/RPO y cierre integral CID en el Sprint 3

## 1. Análisis del Equipo
| Dimensión | Hallazgo del Equipo |
| :--- | :--- |
| **Práctica a mantener** | Transparencia técnica al separar lo *Configurado* de lo *Demostrado* (declarando abiertamente el 3,33 % de pérdida en `FO-10` en lugar de maquillar resultados) y registro cronológico de cambios (`CC-01` a `CC-06`). |
| **Dificultad a corregir** | Falta de marcas de tiempo exactas (`timestamp`) al aplicar cambios en pfSense (impidió calcular el RTO exacto en `FO-03` y `FO-10`) y ausencia de actualización de puntos/fechas en tiempo real en GitHub Projects. |
| **Riesgo operativo detectado** | Dependencia de DHCP únicamente en `BV-FW01` (`R-01`), resolución DNS interna incompleta (`R-02`) y necesidad de optimizar el tiempo de anuncio CARP (`advskew` / VirtualBox promiscuous mode) para bajar la pérdida de paquetes por debajo del 1 %. |

## 2. Plan de Acción de Mejora para el Sprint 3
| ID Acción | Acción de Mejora Concreta | Responsable | Fecha Compromiso | Criterio de Verificación |
| :--- | :--- | :--- | :--- | :--- |
| **ACC-04** | Ajustar intervalos CARP (`advbase`/`advskew`), verificar modo promiscuo en tarjetas virtuales y repetir `FO-10` con captura de `timestamp` exacto. | Ricardo Cuero / José Luis Mosquera | Día 2 Sprint 3 | Pérdida de paquetes ≤ 1 % (`DEC-H03`) y RTO medido ≤ 10 s. |
| **ACC-05** | Completar regla SSH (puerto `2226`) en `VLAN 40`, levantar túneles `WireGuard` con Cali/Guapi y activar `DNS` interno + `DHCP` failover. | Ricardo Cuero | Día 3 Sprint 3 | Resolución de nombres internos (`srv1`, `web1`, `cid-nas`) y handshake VPN activo. |
| **ACC-06** | Desplegar `Syslog` centralizado, `NTP`, `FIM Wazuh` y alertas `Zabbix` en `BV-MON01` (`10.0.20.40`), y regenerar backups XML + hashes de commit. | Marilin Montes | Día 4 Sprint 3 | Alerta FIM/Zabbix verificada y 100 % de `CC-xx` con hash de commit. |
| **ACC-07** | Ejecutar matriz completa de pruebas finales (`AV-01` a `AV-12`, `FO-07`, failover Keepalived y restauración 3-2-1) y actualizar tablero GitHub. | José Luis Mosquera | Cierre Sprint 3 | 16/16 historias cerradas en `Hecho` con evidencias `EV-xx`. |
