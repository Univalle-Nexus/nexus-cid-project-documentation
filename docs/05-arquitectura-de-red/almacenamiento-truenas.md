# Almacenamiento TrueNAS (ZFS, NFS, snapshots, respaldos)

```mermaid
flowchart TB
    subgraph CLIENTES["Clientes"]
        WEB["WEB1 / WEB2 (DMZ)\nClientes NFSv4.2\nmontaje /mnt/pool-cid/web"]
        SRV["SRV1 (respaldos MySQL)\nmysqldump | gzip -9\nSHA-256 | age (AES-256-GCM)"]
        MGMT["CID-MGMT (monitoreo)\nNagios y verificación operativa\n(sin envío de logs)"]
    end

    subgraph NAS["TrueNAS SCALE 25.10.x - CID-NAS (10.0.20.7)\nPool: pool-cid (RAIDZ2, 4 discos + spare)\nKernel 6.12.x | scrub sin errores"]
        WEBDS["dataset: web\nNFS /mnt/pool-cid/web (sin cifrar dataset)\nNFS 2049 sec=sys"]
        EXP["dataset: expedientes\ncifrado AES-256-GCM"]
        MAT["dataset: materiales\ncifrado AES-256-GCM"]
        BK["dataset: backups\nrespaldos age de MySQL (AES-256-GCM)"]
        SNAP["Snapshots ZFS\nHorarios | inmutables\nRetención horaria/diaria/semanal\nSnapshots del proyecto conservados"]
    end

    WEB -->|"NFS 2049 sec=sys"| WEBDS
    SRV -->|"respaldos cifrados (age)"| BK
    MGMT -->|"consulta (sin logs)"| NAS
    WEBDS --- SNAP
    BK --- SNAP
```

## Restauración verificada

- Clon readonly de snapshot web; SHA-256 idéntico.
- RTO 72 s; RPO observado 1162 s.

## Límites de continuidad

- Sin replicación ZFS remota; sin copia offline.
- Estrategia 3-2-1-1-0 incompleta (faltan copia externa/remota, copia offline y segundo host ZFS).
- SMB inactivo; sin envío de logs desde TrueNAS.
