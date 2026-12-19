# Flujo de administración y accesos (VLAN 40)

```mermaid
flowchart LR
    subgraph ORIGENES["Orígenes de administración"]
        MGMT["VLAN 40 Gestión\nCID-MGMT 10.0.40.5"]
        VPN["VPN 10.0.50.0/24\nCliente autenticado con TOTP"]
        WAN["WAN de laboratorio\n(Excepción aceptada del entorno)"]
        LAN["VLAN 10 LAN\nAcceso web bloqueado (timeout)"]
    end

    subgraph PERIMETRO["Perímetro y servicios"]
        FW["CID-FW1 / CID-FW2\nGUI 8443/8444\nSSH 22 a SRV1/SRV2/WEB1/WEB2\nALLOW-VLAN40-ADMIN-FW1/FW2-HTTPS\ny SSH (habilitadas)\nVPN-ADMIN para GUI/MGMT"]
        SVC["Servicios de gestión CID-MGMT"]
    end

    MGMT -->|"HTTPS/SSH"| FW
    VPN -->|"túnel VPN + MFA"| FW
    WAN -->|"excepción 443/80 timeout"| FW
    LAN -. "timeout/bloqueado" .-> FW
    FW --> SVC
```

## Controles asociados

| Control | Estado |
|---|---|
| C3 - VPN MFA y administración VLAN40 | PARCIAL |
| C1 - Segmentación y default deny | CONFIRMADO |
| C5 - AIDE en CID-MGMT | CONFIRMADO |
| C11 - Nagios y alertas | CONFIRMADO |

Pendientes de C3: login TOTP reciente (no repetido); auditoría global de exclusividad admin; MFA para SSH y GUI administrativa; bastión con MFA (diseño no implementado); capturas reales de reglas y respuestas.

Nota de fuente: "La implementación VLAN40 a FW1/FW2 se completó el 15-dic-2026; la auditoría global de exclusividad administrativa permanece pendiente".
