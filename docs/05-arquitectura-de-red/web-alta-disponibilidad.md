# Alta disponibilidad web (Keepalived/VRRP + NFS)

```mermaid
flowchart TB
    subgraph DMZ["VLAN 30 DMZ (10.0.30.0/24)"]
        VIP["VIP Portal 10.0.30.10\nHTTPS 443 (HTTP redirige a HTTPS)\nCertificado de CA Interna\nVRRP/Keepalived"]
        W1["CID-WEB1 (10.0.30.5)\nKeepalived MASTER (prioridad 150)\nVRRP id 30, virtual_router_id 30\nauth PASS\nNginx activo\nhealth_check /healthz\nCliente NFS de TrueNAS"]
        W2["CID-WEB2 (10.0.30.6)\nKeepalived BACKUP (prioridad 100)\nVRRP id 30, estado BACKUP\nauth PASS\nNginx activo\nhealth_check /healthz\nCliente NFS de TrueNAS"]
        VIP --- W1
        VIP -. failover .- W2
    end

    NAS["TrueNAS 10.0.20.7\n/mnt/pool-cid/web\nNFSv4.2 exportado a WEB1 y WEB2\nsec=sys\nContenido compartido (verificado por escritura cruzada)"]

    W1 -->|"NFSv4.2"| NAS
    W2 -->|"NFSv4.2"| NAS

    C[Clientes / VLAN 10] -->|"HTTPS 443"| VIP
```

## Failover controlado (2026-12-11, según fuente)

| Evento | Resultado |
|---|---|
| stop keepalived en WEB1 | WEB2 pasa a MASTER |
| Transferencia VIP | 1,59 s |
| Disponibilidad durante prueba | 66/66 HTTP 200 |
| Retorno de WEB1 | 4,1 s |
| Contenido NFS | intacto |

Límites declarados: WEB2 presenta alertas abiertas de Nagios (HTTPS WARNING y NFS CRITICAL). La garantía se limita a la cota medida en la prueba; no es "cero interrupción".
