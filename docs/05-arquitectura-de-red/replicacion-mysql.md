# Replicación MySQL circular (GTID + TLS)

```mermaid
flowchart LR
    subgraph SRV1["CID-SRV1 (10.0.20.5) - primario (server-id=1)"]
        M1["MySQL 9.7.4\nBIND primario\n/etc/mysql/cid-tls/\nrequire_secure_transport=ON\nRespaldo local cifrado con age"]
    end

    subgraph SRV2["CID-SRV2 (10.0.20.6) - secundario (server-id=2)"]
        M2["MySQL 9.7.4\nBIND secundario\nread_only y super_read_only\nRéplica por GTID (Auto_Position=1)\nTLS con CA verificada"]
    end

    M1 <-->|"Replicación circular GTID + TLS\nTLS 1.2/1.3\ncanal de réplica seguro"| M2
```

## Verificación en vivo (control 4, según fuente)

| Verificación | Resultado |
|---|---|
| SHOW REPLICA STATUS | IO/SQL Yes, lag 0, errores 0 |
| GTID | GTID idénticos y GTID_SUBTRACT vacío |
| CHECKSUM TABLE | 2233199304 en ambos nodos |
| Datos de prueba | 18 filas en `cid_test.ha_log` (ambos nodos) |

## Respaldos y límites

- `mysqldump` -> gzip -> SHA-256 -> age (cifrado). Dataset `pool-cid/backups` (AES-256-GCM en ZFS).
- Restauración de `cid_test` probada en `cid_restore_test`.
- RTO/RPO del failover MySQL no medidos.
- Control 9: failover de base de datos CONFIRMADO por la promoción histórica de SRV2 (2026-12-04) y su reversión a SRV1; RTO 7m22s y RPO 0 no verificados.
