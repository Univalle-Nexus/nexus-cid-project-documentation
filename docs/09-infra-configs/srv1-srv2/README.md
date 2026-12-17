# SRV1 / SRV2 — DNS (BIND) y Base de Datos (MySQL 9.7.4)

Nodos críticos de la VLAN 20 (CID-SRV1: 10.0.20.5 primario y CID-SRV2: 10.0.20.6 réplica).

## 1. Base de Datos MySQL 9.7.4 (GTID + TLS)
![Arquitectura MySQL y replicación](01_mysql_replicacion.png)

* **Replicación circular con GTID** y Auto_Position=1 sobre canal cifrado **TLS 1.2/1.3** (equire_secure_transport=ON).
* **Integridad:** Verificación con CHECKSUM TABLE (2233199304 idéntico en ambos nodos), ead_only y super_read_only en la réplica.
* **Respaldos:** Pipeline mysqldump → gzip → SHA-256 → age hacia TrueNAS (pool-cid/backups).

## 2. DNS BIND 9.20.24 y AdGuard Home
![Arquitectura DNS BIND y AdGuard Home](02_dns_bind_adguard.png)

* **BIND 9.20.24:** Primario (SRV1) y secundario (SRV2) con zonas directas/inversas y transferencia AXFR restringida mediante **TSIG**.
* **Failover:** Probado deteniendo BIND en SRV1; SRV2 continuó respondiendo a AdGuard Home sin pérdida de paquetes.


