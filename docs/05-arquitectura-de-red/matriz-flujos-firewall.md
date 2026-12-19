# Matriz de flujos del firewall (Default-Deny)

```mermaid
flowchart LR
    WAN((WAN / Cualquiera))
    V10[VLAN 10\nUsuarios\n10.0.10.0/24]
    V20[VLAN 20\nServidores\n10.0.20.0/24]
    V30[VLAN 30\nDMZ\n10.0.30.0/24]
    V40[VLAN 40\nGestión\n10.0.40.0/24]
    VPN[VPN Remota\n10.0.50.0/24]
    PORTAL[VIP Portal\n10.0.30.10]
    FW[CID-FW1/FW2]
    NAS[TrueNAS NFS\n10.0.20.7:2049]
    MYSQL[MySQL\n10.0.20.5/6:3306]

    WAN -->|"TCP 80,443\nPERMITIR"| PORTAL
    VPN -->|"UDP 1194\nPERMITIR (MFA TOTP)"| FW
    V10 -->|"TCP 443, TCP/UDP 53\nPERMITIR"| V30
    V10 -->|"TCP 3306\nDENEGAR"| MYSQL
    V10 -->|"TODO\nDENEGAR"| V40
    V20 -->|"TODO salvo DNS\nDENEGAR/RESTRINGIDO"| V30
    V20 -->|"solo DNS 53\nRESTRINGIDO"| V40
    V30 -->|"TCP/UDP 2049\nPERMITIR"| NAS
    V30 -->|"TCP 3306\nDENEGAR"| MYSQL
    V30 -->|"solo DNS 53\nRESTRINGIDO"| V40
    V40 -->|"TCP 22,80,443\nPERMITIR (ADMIN)"| V20
    V40 -->|"TCP 22,80,443\nPERMITIR (ADMIN)"| V30
    V40 -->|"TODO salvo ICMP\nDENEGAR"| V10
    WAN -.->|"CUALQUIERA\nDENEGAR (Default-Deny)"| FW
```

## Tabla 2 — Matriz de flujos (reglas de acceso)

| Origen | Destino | Puerto/Prot. | Acción | Justificación | Pilar CID |
|---|---|---|---|---|---|
| Cualquiera (WAN) | VIP portal (10.0.30.10) | 80, 443 TCP | PERMITIR | Acceso web público a DMZ | D |
| VPN Remota | CID-FW1 (10.20.0.10) | 1194 UDP | PERMITIR | Túnel VPN Remota (MFA TOTP) | C |
| VLAN 10 | VLAN 30 portal / DNS | 443 TCP, 53 TCP/UDP | PERMITIR | VLAN 10 -> VLAN 30 portal / DNS | D |
| VLAN 10 | VLAN 20 (MySQL) | 3306 TCP | DENEGAR | VLAN 10 -> VLAN 20 MySQL 3306 (USER RULE) | C/I |
| VLAN 10 | VLAN 40 Gestión | Todo | DENEGAR | VLAN 10 -> VLAN 40 gestión | C |
| VLAN 20 | VLAN 30 | Todo (salvo 53) | DENEGAR | VLAN 20 -> VLAN 30 (salvo DNS) | C |
| VLAN 20 | VLAN 40 | 53 UDP/TCP | RESTRINGIDO | VLAN 20 -> VLAN 40 (solo DNS) | C/D |
| VLAN 30 | VLAN 20 (NFS) | 2049 TCP/UDP | PERMITIR | VLAN 30 -> VLAN 20 NFS 2049 | D/I |
| VLAN 30 | VLAN 20 (MySQL) | 3306 TCP | DENEGAR | VLAN 30 -> VLAN 20 MySQL 3306 | C/I |
| VLAN 30 | VLAN 40 | 53 UDP/TCP | RESTRINGIDO | VLAN 30 -> VLAN 40 (solo DNS) | C |
| VLAN 40 | VLAN 20 / VLAN 30 | 22 SSH, 80, 443 | PERMITIR | VLAN 40 -> VLAN 20 / VLAN 30 (ADMINISTRACION) | C |
| VLAN 40 | VLAN 10 | Todo (salvo ICMP) | DENEGAR | VLAN 40 -> VLAN 10 (salvo ICMP) | C |
| Cualquiera | Cualquiera | Todo | DENEGAR | Política restrictiva por defecto (Default Deny) | C/I/D |

## Tabla 3 — Cobertura CID (ISO 27001 / NIST / CIS)

| Pilar | Control | Requerimiento / referencia | VMs involucradas | Evidencia de demostración |
|---|---|---|---|---|
| Confidencialidad | Cifrado y VPN | ISO 27001 A.8.24; VPN TLS 1.3; CIS Control 3 | FW1, VPN, VLAN 10, VLAN 20 | Conexión OpenVPN con MFA TOTP cifrada |
| Confidencialidad | Control de acceso / Regla Firewall | NIST CSF PROT | CID-MGMT, VLAN 10, VLAN 20 | Intento VLAN 10 -> MySQL 3306 DENEGADO |
| Integridad | Auditoría de archivos | AIDE FIM (ISO 27001 A.8.14) | srv1, srv2, nas | Alerta instantánea al alterar archivos monitoreados |
| Integridad | Consistencia de datos | NIST CSF PR.DS | CID-SRV1, CID-SRV2 | Sincronización/replicación MySQL y NFS checksums |
| Disponibilidad | Alta disponibilidad | NIST CSF | CID-FW1, CID-FW2 | Conmutación por falla CARP sin corte de tráfico |
| Disponibilidad | Balanceo de servicios | ISO 27001 / keepalived | web1, web2 | Disponibilidad del portal en VIP 10.0.30.10 |
