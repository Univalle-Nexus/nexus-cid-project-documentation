# CID-MGMT — Monitoreo, Integridad y Logs

Servidor central de gestión, observabilidad, auditoría y filtrado DNS en la VLAN 40 (10.0.40.5).

![Arquitectura CID-MGMT](01_arquitectura_cid_mgmt.png)

## Servicios Principales
* **Nagios Core 4.4.6:** Monitoreo activo de 8 hosts y 39 servicios con alertas SMTP TLS (Postfix → Gmail).
* **rsyslog (514 UDP/TCP):** Colector central de logs en /var/log/cid-central/<IP>/remote.log (CID-FW1/FW2, SRV1/SRV2, WEB1/WEB2).
* **AIDE 0.19.3 + uditd:** Control de integridad de archivos (588 entradas verificadas cada 15 min) y auditoría de escritura en kernel.
* **AdGuard Home (:53 / panel :3001):** Resolución DNS interna con filtrado.
* **Chrony (NTP):** Sincronización horaria para correlación forense.

## Limitaciones Declaradas
* TrueNAS no envía logs al colector central syslog.
* Nagios no monitorea Seconds_Behind_Source ni el rol activo/pasivo de MySQL.
* Logs transmitidos sin TLS ni firma digital.


