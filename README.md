<div align="center">

# 🛡️ PROYECTO NEXUS
### Arquitectura de Red Corporativa Descentralizada y Segura bajo la Tríada CID

![Universidad del Valle](https://img.shields.io/badge/Universidad_del_Valle-Sede_Pacífico-B5121B?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-Scrumban-0F4C81?style=for-the-badge)
![Sprint 1](https://img.shields.io/badge/Sprint_1-Completado_100%25-2E7D32?style=for-the-badge)
![Infraestructura](https://img.shields.io/badge/Stack-pfSense_·_WireGuard_·_Linux-1B365D?style=for-the-badge)

**Sede Central (Hub):** Buenaventura &nbsp;|&nbsp; **Sedes Remotas (Spokes):** Cali & Guapi &nbsp;|&nbsp; **Entorno:** VirtualBox (Infraestructura como Código)

</div>

---

##  1. Contexto y Resumen Ejecutivo

**NEXUS** diseña e implementa una infraestructura de red corporativa segura para una empresa agroindustrial del Pacífico colombiano con operación descentralizada en **Buenaventura (Sede Principal)**, **Cali (Planta y Logística)** y **Guapi (Centro de Acopio)**. 

El proyecto reemplaza una topología plana y vulnerable por un modelo **Hub-and-Spoke** segmentado por zonas de confianza, política perimetral *default-deny*, túneles cifrados entre sedes, alta disponibilidad de servicios críticos y monitoreo continuo bajo los tres pilares de la **Tríada CID**:

*  **Confidencialidad:** Segmentación por VLANs, túneles VPN WireGuard (ChaCha20-Poly1305), cifrado TLS 1.3 y control de acceso administrativo con mínimo privilegio y autenticación multifactor (MFA).
*  **Integridad:** Monitoreo de integridad de archivos críticos (FIM), centralización de registros (Syslog), sincronización horaria estricta (NTP) y control de versiones en Git.
*  **Disponibilidad:** Clúster perimetral activo/pasivo (CARP VIP), balanceo de carga para el Portal de Clientes, almacenamiento redundante TrueNAS (RAIDZ1) y esquema de respaldos 3-2-1.

---

##  2. Arquitectura de Red (Topología Hub-and-Spoke)

```mermaid
flowchart TB
    subgraph BV[" SEDE PRINCIPAL (HUB) — BUENAVENTURA"]
        FW_BV[" Clúster Perimetral pfSense<br/>BV-FW01 / BV-FW02 (CARP VIP)"]
        
        subgraph ZONAS["Segmentación Interna por VLANs (Política Default-Deny)"]
            V10[" VLAN 10: Usuarios<br/>10.10.10.0/24"]
            V20[" VLAN 20: Servidores<br/>10.10.20.0/24<br/>(BD Facturación / TrueNAS)"]
            V30[" VLAN 30: Gestión<br/>10.10.30.0/24<br/>(Syslog / Monitoreo / NTP)"]
            V40[" VLAN 40: DMZ<br/>10.10.40.0/24<br/>(Portal Web HA / Correo)"]
        end
        
        FW_BV --- V10
        FW_BV --- V20
        FW_BV --- V30
        FW_BV --- V40
    end

    subgraph CALI[" SEDE REMOTA (SPOKE 1) — CALI"]
        FW_CA[" Firewall pfSense<br/>CA-FW01"]
        LAN_CA[" LAN Operativa Cali<br/>10.20.10.0/24"]
        FW_CA --- LAN_CA
    end

    subgraph GUAPI[" SEDE REMOTA (SPOKE 2) — GUAPI"]
        FW_GU[" Firewall pfSense<br/>GU-FW01"]
        LAN_GU[" LAN Operativa Guapi<br/>10.30.10.0/24"]
        FW_GU --- LAN_GU
    end

    FW_CA <==>|" Túnel WireGuard 1<br/>10.255.1.0/30 (UDP 51820)"| FW_BV
    FW_GU <==>|" Túnel WireGuard 2<br/>10.255.2.0/30 (UDP 51821)"| FW_BV
