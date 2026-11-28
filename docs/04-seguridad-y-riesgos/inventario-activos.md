# Inventario de Activos Críticos — NEXUS

| ID Activo | Nombre / Host | Tipo | Ubicación Lógica / IP | Pilar Crítico | Propietario |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ACT-01** | `BV-FW01` / `BV-FW02` (pfSense) | Cortafuegos Perimetral HA | Buenaventura (WAN / Gateways VLANs) | C / I / D | Integrante 1 |
| **ACT-02** | `CA-FW01` y `GU-FW01` (pfSense) | Cortafuegos Sucursales | Cali (`10.20.10.1`) y Guapi (`10.30.10.1`) | C / D | Integrante 1 |
| **ACT-03** | Túneles VPN WireGuard | Canal de Comunicación | `10.255.1.0/30` y `10.255.2.0/30` | C / I | Integrante 1 |
| **ACT-04** | `BV-SRV01` (Portal y Facturación) | Servidor Web HA | Buenaventura DMZ (`VLAN 40` - `10.10.40.100`) | C / D | Integrante 3 |
| **ACT-05** | `BV-SRV02` (PostgreSQL Primario/Réplica) | Base de Datos | Buenaventura Servidores (`VLAN 20` - `10.10.20.20`) | C / I / D | Integrante 3 |
| **ACT-06** | `BV-MAIL` (Servidor de Correo) | Servicio Crítico | Buenaventura Servidores (`VLAN 20` - `10.10.20.50`) | C / I | Integrante 2 |
| **ACT-07** | `BV-NAS01` (TrueNAS RAIDZ1) | Almacenamiento y Respaldo | Buenaventura Servidores (`VLAN 20` - `10.10.20.30`) | I / D | Integrante 3 |
| **ACT-08** | `BV-MON01` (Zabbix + Wazuh/FIM + NTP) | Monitoreo y Auditoría | Buenaventura Servidores (`VLAN 20` - `10.10.20.40`) | I / D | Integrante 2 |
| **ACT-09** | Repositorio Git y Archivos `config.xml` | Activo de Configuración | GitHub / VLAN Gestión (`10.10.30.0/24`) | I | Integrante 2 |
