# Flujo de respaldo, cifrado y restauración verificada

```mermaid
flowchart LR
    A["1. Origen\nmysqldump\nSRV1 (10.0.20.5)"] --> B["2. Compresión\ngzip -9 (stream)"]
    B --> C["3. Integridad\nSHA-256 sidecar"]
    C --> D["4. Cifrado\nage (x25519)\nAES-256-GCM"]
    D --> E["5. Destino\npool-cid/backups\n(aes-256-gcm, ZFS)"]
    E --> F["6. Snapshot\nTarea periódica e inmutable"]

    subgraph REST["Restauración y validación (control 7, probada 2026-12-13)"]
        R1["Clon de solo lectura\nzfs clone -o readonly=on\nsnapshot -> dataset temporal"]
        R2["Comparación criptográfica\nsha256sum original vs snapshot vs clon"]
        R3["Medición\nRTO técnico 72 s\nRPO observado 1162 s"]
        R4["Cierre\ndestruir clon temporal\nconservar snapshot"]
        R1 --> R2 --> R3 --> R4
    end

    F --> R1
```

## Alcance de la restauración

La restauración probada cubre el dataset web; no equivale a recuperación total del nodo ni de todas las bases MySQL.
