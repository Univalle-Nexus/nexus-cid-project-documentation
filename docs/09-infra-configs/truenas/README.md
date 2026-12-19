# Configuración sanitizada - TrueNAS (CID)

## Almacenamiento y Shares
- **Pool:** pool-cid
- **Dataset Web:** /mnt/pool-cid/web
- **Protocolo:** NFSv3/v4 restringido a la subred DMZ (10.0.30.0/24)

## Seguridad y Respaldos
- Credenciales de administración y llaves SSH omitidas intencionalmente.
- Snapshots periódicos habilitados sobre pool-cid/web.
- Replicación / respaldo programado según política de retención del proyecto.
