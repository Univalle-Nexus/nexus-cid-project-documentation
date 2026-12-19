# Flujo de autenticación VPN con MFA (TOTP)

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente VPN
    participant O as OpenVPN (CID-FW1)\nUDP 1194
    participant R as FreeRADIUS (sitio local)
    participant G as google_authenticator (TOTP)
    participant T as Túnel asignado 10.0.50.2
    participant A as Acceso admin (FW GUI 8443/8444, CID-MGMT :3001)

    C->>O: Conexión UDP 1194 + usuario + contraseña + código TOTP
    O->>R: plugin RADIUS (validación usuario)
    R->>G: módulo TOTP (código temporal)
    G-->>R: TOTP OK
    R-->>O: Login OK
    O-->>C: Sesión TLS establecida (MULTI_sva 10.0.50.2)
    O->>T: Asignación IP pool 10.0.50.0/24
    C->>A: Acceso administrativo tras el túnel (reglas VPN-ADMIN)

    Note over O,R: Evidencia histórica (2026-12-09 19:16:10):\ngoogleauth OK, radiusd Login OK y MULTI_sva con 10.0.50.2
```

## Límites vigentes

- TOTP reciente: PENDIENTE (sin token de prueba reciente).
- FW2 no tiene OpenVPN ni RADIUS: sin redundancia VPN/MFA.
- El bastión administrativo en CID-MGMT es diseño no implementado; MFA no cubre SSH/GUI.
- Acceso administrativo tras el túnel: VPN GUI FW1/FW2 (8443/8444) y CID-MGMT :3001. Reglas VPN-ADMIN confirmadas por tracker.
