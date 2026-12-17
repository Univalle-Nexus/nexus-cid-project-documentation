 <div align="center">

# 🛡️ NEXUS
## Proyecto CID
### Implementación y administración de una red corporativa descentralizada y segura bajo la Tríada CID

![Universidad del Valle](https://img.shields.io/badge/Universidad_del_Valle-Sede_Pacífico-B5121B?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.22-0F4C81?style=for-the-badge)
![pfSense](https://img.shields.io/badge/pfSense_CE-2.7.2-1B365D?style=for-the-badge)
![Seguridad](https://img.shields.io/badge/Seguridad-Tr%C3%ADada_CID-2E7D32?style=for-the-badge)

**Corte documental:** 15 de diciembre de 2026  

*Confidencialidad · Integridad · Disponibilidad*

</div>

---

# 1. Introducción y contexto del proyecto

**NEXUS** es un proyecto académico de ciberseguridad orientado al diseño, implementación, administración y evaluación de una infraestructura de red corporativa descentralizada y segura, aplicando los principios de la **Tríada CID: Confidencialidad, Integridad y Disponibilidad**.

El escenario plantea una organización agroindustrial con 120 usuarios distribuidos en tres sedes:

| Sede | Ubicación | Usuarios |
|---|---|---:|
| Principal | Buenaventura | 65 |
| Sucursal | Cali | 35 |
| Sucursal | Guapi | 20 |
| **Total** | | **120** |

La infraestructura busca superar las limitaciones de una arquitectura de red plana mediante la segmentación de los recursos, la implementación de controles de seguridad, la administración centralizada, la autenticación segura y los mecanismos de continuidad operativa.

## 1.1. Alcance real del laboratorio

Es importante diferenciar la arquitectura propuesta de la infraestructura efectivamente desplegada.

El laboratorio reproduce una única sede simulada sobre un equipo físico mediante **Oracle VirtualBox 7.2.22**, con ocho máquinas virtuales de infraestructura y un cliente adicional para pruebas de seguridad.

Las sedes de Cali y Guapi, así como los enlaces WAN y la comunicación entre sucursales, hacen parte del diseño lógico de la solución. No se consideran infraestructura multisede desplegada ni túneles sitio a sitio implementados en el laboratorio.

Por tanto, los resultados técnicos documentados corresponden a la infraestructura virtual efectivamente construida y probada.

# 2. Objetivos del proyecto

## 2.1. Objetivo general

Diseñar, implementar y evaluar una infraestructura de red corporativa descentralizada y segura para una organización agroindustrial, mediante la aplicación de controles tecnológicos y administrativos que garanticen la confidencialidad, integridad y disponibilidad de la información y los servicios de red.

## 2.2. Objetivos específicos

- Identificar y clasificar los activos tecnológicos y de información de la organización.
- Analizar las amenazas, vulnerabilidades y riesgos asociados a la infraestructura.
- Diseñar una arquitectura de red segmentada mediante VLAN y zonas de confianza.
- Implementar controles de seguridad perimetral y mecanismos de acceso seguro.
- Establecer mecanismos de alta disponibilidad para los servicios críticos.
- Proteger la información mediante cifrado, respaldos, replicación y controles de integridad.
- Implementar herramientas de monitoreo, auditoría y centralización de registros.
- Ejecutar pruebas técnicas que permitan verificar la efectividad de los controles implementados.
- Documentar los resultados, las evidencias, los riesgos residuales y las oportunidades de mejora.

# 3. Fundamentos de seguridad: Tríada CID

La arquitectura de NEXUS se fundamenta en tres principios:

## 3.1. Confidencialidad

Busca garantizar que la información y los recursos solo sean accesibles para usuarios y servicios autorizados.

Controles contemplados:

- Segmentación de red mediante VLAN 802.1Q.
- Políticas de firewall bajo el principio Default-Deny.
- Acceso remoto administrativo mediante OpenVPN.
- Autenticación centralizada con FreeRADIUS y segundo factor TOTP.
- Comunicación cifrada mediante TLS 1.2/1.3.
- Replicación MySQL con `require_secure_transport=ON`.
- Respaldos cifrados mediante age (`mlkem768x25519`).
- Datasets ZFS cifrados con AES-256-GCM.

## 3.2. Integridad

Busca garantizar que la información permanezca completa, consistente y protegida frente a modificaciones no autorizadas.

Controles contemplados:

- Replicación MySQL mediante GTID.
- Verificación de datos mediante `CHECKSUM TABLE`.
- Almacenamiento ZFS RAIDZ2.
- Verificación periódica mediante scrub.
- Monitoreo de integridad de archivos con AIDE 0.19.3.
- Auditoría de eventos mediante auditd.
- Centralización de registros con rsyslog.
- Sincronización horaria mediante NTP/Chrony.
- Manifiestos de verificación SHA-256.

## 3.3. Disponibilidad

Busca mantener los servicios tecnológicos accesibles y operativos ante fallos o interrupciones.

Controles contemplados:

- Alta disponibilidad perimetral mediante pfSense CE 2.7.2.
- Protocolo CARP, pfsync y Kea DHCP HA.
- Alta disponibilidad web mediante Nginx y Keepalived.
- VIP web `10.0.30.10`.
- DNS primario y secundario mediante BIND.
- Almacenamiento redundante ZFS RAIDZ2.
- Snapshots para recuperación.
- Monitoreo mediante Nagios Core 4.4.6.
- Pruebas de respaldo y restauración.

# 4. Arquitectura general de la solución

4.0. Vista conceptual de la Tríada CID
El siguiente esquema relaciona los objetivos de seguridad con los controles descritos en este README. Resume la distribución de controles; no sustituye las pruebas individuales de cada uno.
```mermaid
flowchart TB
    CID["NEXUS - Seguridad de la información"]
    C["CONFIDENCIALIDAD"]
    I["INTEGRIDAD"]
    A["DISPONIBILIDAD"]

    CID --> C
    CID --> I
    CID --> A

    C --> C1["Segmentación VLAN y reglas Default-Deny"]
    C --> C2["OpenVPN + FreeRADIUS + TOTP"]
    C --> C3["TLS y cifrado de respaldos / datasets"]

    I --> I1["GTID y CHECKSUM TABLE"]
    I --> I2["AIDE + auditd + rsyslog"]
    I --> I3["SHA-256 y sincronización horaria"]

    A --> A1["CARP + pfsync + Kea HA"]
    A --> A2["Nginx + Keepalived + VIP"]
    A --> A3["ZFS RAIDZ2 + snapshots + restauración"]
    A --> A4["Nagios"]
```

## 4.1. Diseño de red y segmentación

La infraestructura utiliza una arquitectura segmentada por zonas de confianza, con una política perimetral de denegación predeterminada.

Las zonas definidas son:

| Segmento | Función |
|---|---|
| WAN | Conectividad externa simulada |
| VLAN 10 | Usuarios y estaciones de trabajo |
| VLAN 20 | Servidores y almacenamiento |
| VLAN 30 | Zona desmilitarizada (DMZ) |
| VLAN 40 | Gestión y administración |
| VPN | Acceso remoto administrativo |
| SYNC | Sincronización del clúster perimetral |

## 4.2. Diagrama de arquitectura

4.2. Diagrama de arquitectura
```mermaid
flowchart TB
    WAN["WAN Laboratorio<br/>10.20.0.0/24"]

    subgraph HA["CLÚSTER PERIMETRAL - pfSense CE 2.7.2"]
        FW1["CID-FW1 MASTER<br/>10.20.0.10<br/>10.0.99.1<br/>CARP / Kea Primary<br/>OpenVPN / FreeRADIUS / Suricata"]
        FW2["CID-FW2 BACKUP<br/>10.20.0.11<br/>10.0.99.2<br/>CARP / Kea Standby<br/>Suricata"]
        FW1 <-->|"SYNC / pfsync / Kea HA"| FW2
    end

    WAN --> FW1
    WAN --> FW2

    VPN["Administrador remoto<br/>OpenVPN 10.0.50.0/24"]
    VPN -.-> FW1

    subgraph VLAN10["VLAN 10 - USUARIOS"]
        CLI["Estaciones de trabajo<br/>DHCP .20-.254<br/>10.0.10.0/24"]
    end

    subgraph VLAN20["VLAN 20 - SERVIDORES"]
        SRV1["SRV1<br/>BIND Primario<br/>MySQL Primario"]
        SRV2["SRV2<br/>BIND Secundario<br/>MySQL Réplica"]
        NAS["TrueNAS SCALE<br/>ZFS RAIDZ2<br/>NFSv4.2"]
        SRV1 <-->|"GTID / TLS<br/>BIND AXFR + TSIG"| SRV2
    end

    subgraph VLAN30["VLAN 30 - DMZ"]
        WEBVIP["VIP Portal<br/>10.0.30.10"]
        WEB1["WEB1<br/>Nginx / Keepalived MASTER"]
        WEB2["WEB2<br/>Nginx / Keepalived BACKUP"]
        WEBVIP --- WEB1
        WEBVIP --- WEB2
    end

    subgraph VLAN40["VLAN 40 - GESTIÓN"]
        MGMT["CID-MGMT<br/>Nagios / rsyslog<br/>AdGuard / AIDE / auditd<br/>Chrony / Postfix"]
    end

    FW1 --> VLAN10
    FW2 --> VLAN10
    FW1 --> VLAN20
    FW2 --> VLAN20
    FW1 --> VLAN30
    FW2 --> VLAN30
    FW1 --> VLAN40
    FW2 --> VLAN40

    CLI -->|"HTTPS 443"| WEBVIP
    CLI -->|"DNS 53"| MGMT
    WEB1 -->|"NFS 2049"| NAS
    WEB2 -->|"NFS 2049"| NAS
    MGMT -->|"Monitoreo y administración"| VLAN20
    MGMT -->|"Monitoreo y administración"| VLAN30
```

## 4.3. Direccionamiento IP

| Segmento | Subred | Interfaz | Gateway VIP |
|---|---|---|---|
| WAN | 10.20.0.0/24 | em5 | 10.20.0.12 |
| VLAN 10 | 10.0.10.0/24 | em1 | 10.0.10.1 |
| VLAN 20 | 10.0.20.0/24 | em2 | 10.0.20.1 |
| VLAN 30 | 10.0.30.0/24 | em3 | 10.0.30.1 |
| VLAN 40 | 10.0.40.0/24 | em4 | 10.0.40.1 |
| VPN | 10.0.50.0/24 | ovpns1 | 10.0.50.1 |
| SYNC | 10.0.99.0/24 | em0 | No aplica |

Las direcciones de gateway corresponden a las VIP de CARP, excepto el segmento VPN, que utiliza la interfaz de OpenVPN configurada en FW1.

## 4.4. Matriz de comunicación entre zonas

| Origen | Destino | Comunicación | Política |
|---|---|---|---|
| VLAN 10 | VLAN 30 | HTTPS 443 | Permitida |
| VLAN 10 | VLAN 40 | DNS 53 | Permitida |
| VLAN 10 | VLAN 20 | MySQL 3306 | Bloqueada |
| VLAN 10 | VLAN 40 | GUI administrativa 80/443 | Bloqueada |
| VLAN 30 | VLAN 20 | NFS 2049 | Permitida |
| VLAN 30 | VLAN 20 | MySQL 3306 / DNS 53 | Bloqueada |
| VLAN 40 | VLAN 20 | SSH 22 / MySQL de monitoreo | Permitida según reglas |
| VLAN 40 | VLAN 30 | SSH 22 / HTTPS administrativo | Permitida según reglas |
| VLAN 40 | VLAN 20 | SMB 445 | Bloqueada |
| VPN | VLAN 40 | SSH 22 / HTTPS 8443-8444 / Panel 3001 | Permitida según reglas |

Las comunicaciones están sujetas a las reglas efectivamente configuradas en el firewall. La matriz representa la política de acceso prevista y debe contrastarse con las pruebas de conectividad y bloqueo.

4.5. Vista de segmentación y control de comunicaciones
Este diagrama representa las zonas de red desplegadas en el laboratorio y los flujos principales documentados. Las flechas no implican que exista comunicación irrestricta entre segmentos: el tráfico está sujeto a las reglas del firewall y a la matriz de comunicación anterior.
```mermaid
flowchart TB
    FW["Clúster pfSense<br/>CARP / reglas de firewall"]

    U["VLAN 10<br/>Usuarios<br/>10.0.10.0/24"]
    S["VLAN 20<br/>Servidores<br/>10.0.20.0/24"]
    D["VLAN 30<br/>DMZ<br/>10.0.30.0/24"]
    M["VLAN 40<br/>Gestión<br/>10.0.40.0/24"]
    V["VPN administrativa<br/>10.0.50.0/24"]
    Y["SYNC<br/>10.0.99.0/24"]

    FW --> U
    FW --> S
    FW --> D
    FW --> M
    V -->|"Acceso administrativo filtrado"| FW
    FW <-->|"pfsync / Kea HA"| Y

    U -->|"HTTPS 443"| D
    U -->|"DNS 53"| M
    D -->|"NFS 2049"| S
    M -->|"Monitoreo / administración autorizada"| S
    M -->|"Monitoreo / administración autorizada"| D
    U -.->|"MySQL 3306 bloqueado"| S
    D -.->|"MySQL y DNS no autorizados bloqueados"| S
```
Cali y Guapi no se representan como segmentos desplegados: pertenecen al diseño lógico multisede y no forman parte de las pruebas del laboratorio actual.

# 5. Inventario de infraestructura tecnológica

El laboratorio está compuesto por ocho máquinas virtuales principales y un cliente adicional de pruebas.

| ID | Hostname | Sistema operativo | IP principal | SSH Host | Función |
|---|---|---|---|---|---|
| VM-01 | CID-FW1 | pfSense CE 2.7.2 | 10.20.0.10 | 2225 | Firewall MASTER, CARP, Kea, OpenVPN, FreeRADIUS y Suricata |
| VM-02 | CID-FW2 | pfSense CE 2.7.2 | 10.20.0.11 | 2229 | Firewall BACKUP, CARP, Kea y Suricata |
| VM-03 | CID-MGMT | Ubuntu 26.10 | 10.0.40.5 | 2228 | Nagios, rsyslog, AdGuard, AIDE, auditd, Postfix y Chrony |
| VM-04 | SRV1 | Ubuntu 26.10 | 10.0.20.5 | 2224 | BIND primario y MySQL primario |
| VM-05 | SRV2 | Ubuntu 26.10 | 10.0.20.6 | 2223 | BIND secundario y MySQL réplica |
| VM-06 | WEB1 | Ubuntu 26.10 | 10.0.30.5 | 2226 | Nginx, Keepalived MASTER y NFS |
| VM-07 | WEB2 | Ubuntu 26.10 | 10.0.30.6 | 2227 | Nginx, Keepalived BACKUP y NFS |
| VM-08 | TrueNAS | TrueNAS SCALE 25.10.8 | 10.0.20.7 | 2230 | ZFS RAIDZ2, NFS y snapshots |
| VM-09 | Cliente de pruebas | Lab Client | 10.0.10.20 | — | Pruebas de seguridad, tcpdump, VLAN y DHCP |

**Direcciones adicionales importantes:**

- FW1: gestión `10.0.40.2` y SYNC `10.0.99.1`.
- FW2: gestión `10.0.40.3` y SYNC `10.0.99.2`.
- Portal web: VIP `10.0.30.10`.
- Cliente de pruebas adicional: dirección de servicio `10.0.20.21`, según la configuración utilizada.

# 6. Tecnologías y servicios implementados

## 6.1. Seguridad perimetral

- pfSense CE 2.7.2.
- CARP con cinco VHID.
- pfsync para sincronización de estados.
- XMLRPC para sincronización de configuración.
- Kea DHCP HA.
- Suricata 7.0.8 como IDS.
- OpenVPN para acceso remoto.
- FreeRADIUS y TOTP para autenticación multifactor.

## 6.2. Servicios de red

- BIND 9.20.24.
- AdGuard Home.
- DHCP mediante Kea.
- NTP/Chrony.
- DNS primario y secundario.
- Transferencias de zona DNS protegidas mediante TSIG.

## 6.3. Servicios web

- Nginx.
- Keepalived.
- VRRP.
- VIP `10.0.30.10`.
- HTTPS mediante CA interna.
- NFSv4.2 para almacenamiento compartido.

## 6.4. Bases de datos y almacenamiento

- MySQL 9.7.4.
- Replicación mediante GTID.
- `read_only=1`.
- `super_read_only=1`.
- `require_secure_transport=ON`.
- TrueNAS SCALE 25.10.8.
- ZFS RAIDZ2.
- Cuatro discos y un disco de reserva.
- Snapshots.
- Datasets cifrados AES-256-GCM.

## 6.5. Monitoreo y auditoría

- Nagios Core 4.4.6.
- rsyslog.
- AIDE 0.19.3.
- auditd.
- Chrony.
- Postfix con TLS.

# 7. Flujos técnicos y mecanismos de protección

## 77.1. Respaldo cifrado y restauración (Control 7)
El proceso de respaldo contempla las siguientes etapas:
```mermaid
flowchart LR
    DB["SRV1 - MySQL<br/>mysqldump --single-transaction"]
    COMP["Compresión<br/>gzip -9"]
    HASH["Integridad<br/>SHA-256"]
    AGE["Cifrado<br/>age mlkem768x25519"]
    NAS["TrueNAS<br/>pool-cid/backups"]
    SNAP["Snapshots ZFS<br/>Programados"]
    REST["Clon de restauración<br/>Solo lectura"]

    DB --> COMP --> HASH --> AGE --> NAS --> SNAP --> REST
```

Resultados documentados de la prueba del 13 de diciembre de 2026:

| Indicador | Resultado |
|---|---:|
| RTO técnico observado | 72 segundos |
| RPO observado | 1162 segundos |
| Verificación | Clon de solo lectura y SHA-256 |

Estos resultados corresponden a la prueba documentada y no representan una garantía de recuperación para todas las condiciones de fallo.

7.2. Autenticación remota administrativa con MFA (Control 3)
```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrador
    participant VPN as CID-FW1 OpenVPN
    participant RAD as FreeRADIUS
    participant TOTP as Autenticador TOTP
    participant MGMT as VLAN 40

    Admin->>VPN: Solicitud de conexión y credenciales
    VPN->>RAD: Access-Request
    RAD->>TOTP: Validación del segundo factor
    TOTP-->>RAD: Resultado de autenticación
    RAD-->>VPN: Access-Accept
    VPN-->>Admin: Asignación IP 10.0.50.2
    Admin->>MGMT: Acceso administrativo autorizado
```
La autenticación remota utiliza OpenVPN sobre UDP 1194, FreeRADIUS y códigos TOTP basados en RFC 6238.

**Consideración de disponibilidad:** el servicio OpenVPN y FreeRADIUS se encuentra configurado en FW1. No debe afirmarse que la autenticación VPN tiene redundancia automática en FW2 mientras no exista una prueba que demuestre esa capacidad.

7.3. Flujo de respaldo, conservación y recuperación
El flujo siguiente resume el recorrido del respaldo y la validación de restauración documentados en el Control 7.
```mermaid
flowchart TD
    A["Base de datos MySQL en SRV1"]
    B["Dump consistente<br/>mysqldump --single-transaction"]
    C["Compresión gzip"]
    D["Manifiesto SHA-256"]
    E["Cifrado age"]
    F["Almacenamiento TrueNAS"]
    G["Snapshots ZFS"]
    H["Clon de restauración de solo lectura"]
    I["Verificación SHA-256"]
    J["Medición de RTO y RPO<br/>registro de evidencia"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

# 8. Gestión del proyecto y metodología de trabajo

NEXUS no se limita a la construcción de infraestructura tecnológica. Su desarrollo contempla la planificación, seguimiento, implementación y evaluación de los controles de seguridad mediante una metodología de trabajo ágil.

La gestión se organiza mediante:

- Identificación de interesados.
- Definición del alcance y objetivos.
- Inventario y clasificación de activos.
- Identificación de amenazas y vulnerabilidades.
- Evaluación y tratamiento de riesgos.
- Organización del Product Backlog.
- Definición de épicas e historias de usuario.
- Planificación y seguimiento de sprints.
- Registro de tareas, responsables y avances.
- Seguimiento mediante tablero de trabajo.
- Documentación de cambios, pruebas y evidencias.

## 8.1. Historias de usuario y trazabilidad

El proyecto cuenta con un backlog de historias de usuario HU-01 a HU-24, distribuidas en diferentes incrementos de trabajo.

Las historias deben relacionarse con los controles técnicos, las tareas de implementación, los casos de prueba y sus respectivas evidencias.

La finalización de una historia no debe determinarse únicamente por la configuración de una herramienta. Se requiere revisar la implementación, ejecutar las pruebas correspondientes y conservar evidencia verificable.

## 8.2. Organización de los sprints

La distribución de trabajo contempla tres sprints:

- **Sprint 1:** preparación, identificación de activos, análisis inicial y controles base.
- **Sprint 2:** implementación de controles técnicos, configuración de servicios, pruebas y documentación del incremento.
- **Sprint 3:** validación, corrección de observaciones, pruebas complementarias y consolidación del informe final.

Los sprints representan incrementos de trabajo; no significan que todos los controles del backlog estén implementados o aprobados.

8.3. Flujo de trabajo de los tres sprints
La siguiente vista resume la organización de las historias identificadas en el material de planificación. HU-02 y HU-03 se planifican inicialmente, pero su ejecución técnica se desarrolla en incrementos posteriores.
```mermaid
flowchart LR
    subgraph S1["SPRINT 1 - Preparación y análisis"]
        H05["HU-05<br/>Alcance e interesados"]
        H06["HU-06<br/>Backlog y planificación"]
        H07["HU-07<br/>Inventario de activos"]
        H08["HU-08<br/>Arquitectura y flujos"]
        H16["HU-16<br/>Amenazas y vulnerabilidades"]
        H17["HU-17<br/>Evaluación de riesgos"]
    end

    subgraph S2["SPRINT 2 - Implementación"]
        H04["HU-04<br/>Disponibilidad del portal"]
        H09["HU-09<br/>Mínimo privilegio"]
        H10["HU-10<br/>Cifrado de datos"]
        H11["HU-11<br/>Logs e integración horaria"]
        H12["HU-12<br/>Versionado de configuración"]
        H13["HU-13<br/>Monitoreo y continuidad"]
        H02["HU-02<br/>Respaldo y recuperación"]
        H03["HU-03<br/>Integridad de archivos"]
    end

    subgraph S3["SPRINT 3 - Validación y cierre"]
        H14["HU-14<br/>Pruebas y evidencias"]
        H15["HU-15<br/>Documentación y sustentación"]
    end

    S1 --> S2 --> S3
```

# 9. Análisis de amenazas, vulnerabilidades y riesgos

El análisis de riesgos permite identificar situaciones que pueden comprometer la seguridad de la infraestructura y establecer acciones de tratamiento.

El proyecto contempla:

- Inventario de activos tecnológicos y de información.
- Identificación de amenazas y vulnerabilidades.
- Matriz con al menos 12 escenarios de amenazas y vulnerabilidades.
- Registro de al menos 10 riesgos.
- Evaluación de probabilidad e impacto.
- Determinación del riesgo inherente.
- Definición de controles de tratamiento.
- Evaluación del riesgo residual.

La valoración de riesgos debe estar relacionada con los controles implementados y con las evidencias obtenidas durante las pruebas.

9.1. Ciclo de gestión y tratamiento del riesgo
Este diagrama muestra la relación entre inventario, análisis de amenazas, valoración de riesgos, implementación de controles y validación. Si una prueba no cumple el resultado esperado, el control debe volver a revisión y tratamiento.
```mermaid
flowchart TD
    A["HU-07<br/>Inventario de activos"]
    B["HU-08<br/>Arquitectura y flujos"]
    C["HU-16<br/>Amenazas y vulnerabilidades"]
    D["HU-17<br/>Valoración de riesgos<br/>Probabilidad x Impacto"]
    E["Priorización y tratamiento"]
    F["Implementación de controles<br/>Sprints 2 y 3"]
    G["HU-14<br/>Pruebas y evidencias"]
    H{"¿Resultado esperado?"}
    I["Registrar evidencia<br/>y estimar riesgo residual"]
    J["Registrar hallazgo<br/>y acción correctiva"]
    K["Repetir prueba"]

    A --> C
    B --> C
    C --> D --> E --> F --> G --> H
    H -->|"Sí"| I
    H -->|"No"| J --> K --> G
```

# 10. Pruebas técnicas y validación de controles

Las pruebas permiten comprobar el comportamiento real de los mecanismos de seguridad y determinar si cumplen los objetivos establecidos.

Entre las validaciones técnicas contempladas se encuentran:

| Área | Validación |
|---|---|
| Segmentación | Comunicación permitida y bloqueada entre VLAN |
| Firewall | Aplicación de reglas Default-Deny |
| Alta disponibilidad perimetral | Conmutación CARP y sincronización pfsync |
| DHCP | Asignación y continuidad mediante Kea HA |
| DNS | Resolución primaria y secundaria |
| Portal web | Acceso HTTPS y conmutación Keepalived |
| Base de datos | Replicación GTID y transporte cifrado |
| Respaldos | Cifrado, integridad y restauración |
| Almacenamiento | RAIDZ2, snapshots y scrub |
| Acceso remoto | OpenVPN, FreeRADIUS y TOTP |
| Integridad | Detección de cambios mediante AIDE |
| Auditoría | Centralización de logs y sincronización horaria |

## 10.1. Resultados técnicos documentados

Entre los resultados registrados se encuentran:

- Configuración de segmentación mediante VLAN.
- Implementación del clúster perimetral CARP.
- Configuración de Kea DHCP HA.
- Implementación de Keepalived con VIP `10.0.30.10`.
- Restauración de respaldos en clones.
- Implementación de almacenamiento RAIDZ2.
- Revisión de pfsync y XMLRPC.
- Implementación de servicios de monitoreo y auditoría.

**Observación de alta disponibilidad:** en una prueba de conmutación CARP se registró una pérdida de paquetes del 3,33 %, frente al umbral objetivo del 1 %. Por ello, este resultado debe conservarse como una observación pendiente de corrección y nueva validación.

No se deben presentar los resultados de configuración como prueba automática de cumplimiento.

10.2. Continuidad de servicios y recuperación
El esquema reúne los mecanismos de continuidad mencionados en el proyecto. Cada mecanismo debe evaluarse con su prueba y evidencia correspondiente; el diagrama no significa que todos los escenarios de conmutación hayan sido aprobados.
```mermaid
flowchart TD
    A["Servicio crítico"]
    B["Detección o identificación del fallo"]
    C{"¿Qué componente está afectado?"}

    D["Perímetro<br/>CARP / pfsync"]
    E["Portal web<br/>Keepalived / VIP"]
    F["Base de datos<br/>Replicación MySQL"]
    G["Información respaldada<br/>Restauración desde TrueNAS"]

    H["Verificar recuperación<br/>conectividad, servicio e integridad"]
    I["Medir resultado<br/>tiempo, pérdida y consistencia"]
    J["Documentar evidencia<br/>y observaciones"]

    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I --> J
```

10.3. Trazabilidad: de la historia de usuario a la evidencia
La trazabilidad permite demostrar qué necesidad originó una tarea, qué control se implementó y con qué prueba se verificó.
```mermaid
flowchart LR
    A["Necesidad / requisito"]
    B["Épica"]
    C["Historia de usuario"]
    D["Tareas técnicas"]
    E["Implementación"]
    F["Caso de prueba"]
    G["Evidencia"]
    H["Criterio de aceptación"]

    A --> B --> C --> D --> E --> F --> G --> H
```
# 11. Criterios de cumplimiento y evidencias

NEXUS adopta el siguiente criterio de evaluación:

> Un control sin evidencia verificable no se declara implementado.

Para considerar una historia o control como completado se requiere:

1. Implementación técnica revisada.
2. Configuración correspondiente.
3. Caso de prueba definido.
4. Resultado esperado y resultado obtenido.
5. Evidencia verificable.
6. Documentación y trazabilidad.
7. Revisión de observaciones y riesgos residuales.

Los estados de seguimiento son:

| Estado | Significado |
|---|---|
| Implementado y validado | Configurado y respaldado por pruebas satisfactorias |
| Implementado con observaciones | Existe implementación, pero presenta resultados parciales o desviaciones |
| En desarrollo | Se encuentra en proceso de implementación |
| Pendiente | No cuenta con implementación terminada |
| Diseñado / propuesto | Hace parte de la arquitectura o planificación, pero no está desplegado |

# 12. Consideraciones y limitaciones del laboratorio

Para interpretar correctamente los resultados del proyecto se deben considerar las siguientes limitaciones:

- La infraestructura desplegada corresponde a una sede simulada.
- Cali y Guapi hacen parte del diseño lógico, no de un despliegue multisede probado.
- No se han demostrado túneles WAN sitio a sitio.
- La autenticación OpenVPN y FreeRADIUS está concentrada en FW1.
- Los resultados de alta disponibilidad deben evaluarse con base en las métricas de las pruebas.
- La configuración de un servicio no demuestra por sí sola su disponibilidad o efectividad.
- Los resultados obtenidos corresponden al entorno virtual de laboratorio y no constituyen una certificación de seguridad de producción.

# 13. Resultados y aportes del proyecto

El desarrollo de NEXUS permite integrar conceptos de administración de redes, seguridad perimetral, segmentación, autenticación, almacenamiento seguro, continuidad operativa, monitoreo y gestión de riesgos.

Entre sus principales aportes se encuentran:

- Diseño de una arquitectura de red corporativa segmentada.
- Implementación de controles asociados a la Tríada CID.
- Integración de mecanismos de alta disponibilidad.
- Protección de datos en tránsito y almacenamiento.
- Automatización y verificación de respaldos.
- Centralización de registros y monitoreo.
- Evaluación técnica mediante pruebas.
- Documentación de hallazgos y riesgos residuales.

# 14. Conclusión

NEXUS representa una propuesta de infraestructura corporativa segura que integra la administración de redes y la ciberseguridad bajo los principios de confidencialidad, integridad y disponibilidad.

El proyecto demuestra la importancia de diseñar una infraestructura considerando no solamente la conectividad, sino también la protección de la información, la segmentación de los recursos, la autenticación de usuarios, la continuidad de los servicios y la capacidad de detectar y responder ante incidentes.

Asimismo, el proceso de implementación permite reconocer que la seguridad no se demuestra únicamente mediante configuraciones: requiere pruebas, evidencias, seguimiento y evaluación permanente.

De esta manera, NEXUS constituye un ejercicio integral de diseño, implementación y gestión de seguridad informática, orientado a una organización agroindustrial con operación proyectada en Buenaventura, Cali y Guapi.

---

<div align="center">

**NEXUS – Proyecto CID**

*Confidencialidad · Integridad · Disponibilidad*

**Universidad del Valle – Sede Pacífico**

</div>
