# TrueNAS SCALE — Almacenamiento y Respaldos

Servidor de almacenamiento compartido y respaldos cifrados en la VLAN 20 (10.0.20.7).

![Arquitectura TrueNAS](01_arquitectura_truenas.png)

## Configuración Principal
* **Pool ZFS pool-cid:** RAIDZ2 (ONLINE, 4 discos + spare), scrub sin errores.
* **Datasets:** web (NFSv4.2 para WEB1/WEB2 en /mnt/pool-cid/web), expedientes, materiales y ackups (cifrados con AES-256-GCM).
* **Snapshots y Restauración:** Snapshots horarios/diarios/semanales; restauración verificada con hash SHA-256 idéntico (**RTO: 72 s**, **RPO observado: 1162 s**).

## Límites de Continuidad
* Estrategia 3-2-1-1-0 parcial en laboratorio: faltan copia externa/remota, copia offline y segundo host ZFS.
* Sin envío de logs hacia CID-MGMT.


