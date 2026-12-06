# Registro y Matriz de Riesgos — NEXUS

* **Issue vinculado:** `HU-17`
* **Milestone:** `Sprint 1 - Planeación`
* **Metodología:** 10 riesgos (6 técnicos y 4 de gestión), redactados bajo la estructura *Causa – Evento – Consecuencia*. Valoración mediante escala de probabilidad e impacto de 1 a 5.
* **Fórmula:** $\text{Exposición} = \text{Probabilidad (P)} \times \text{Impacto (I)}$

---

## 1. Criterios de Valoración

La valoración de los riesgos se realiza considerando dos dimensiones:

* **Probabilidad (P):** Posibilidad de que ocurra el evento de riesgo (escala 1 a 5).
* **Impacto (I):** Nivel de afectación que tendría sobre la confidencialidad, integridad, disponibilidad o cumplimiento de los objetivos del proyecto (escala 1 a 5).

La exposición se calcula multiplicando ambos valores:

$$\text{Exposición} = P \times I$$

| Exposición | Nivel |
| :---: | :---: |
| **1 – 4** | Bajo |
| **5 – 9** | Moderado |
| **10 – 16** | Alto |
| **17 – 25** | Crítico |

La valoración residual representa la exposición estimada después de aplicar los controles y acciones de tratamiento.

---

## 2. Matriz Maestra de Riesgos (Inherente vs. Residual)

| ID | Tipo | Descripción (Causa – Evento – Consecuencia) | Activo / Proceso | Pilar | Propietario | Disparador | Inherente (P×I) | Nivel | Tratamiento (Acción y Tarea) | Residual (P×I) | Estado |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **R-01** | Técnico | Debido a reglas de firewall excesivamente permisivas entre VLAN, un usuario comprometido podría acceder directamente a `BV-SRV02`, provocando la exposición o alteración de datos de facturación. | Base de datos de facturación (`ACT-05`) e infraestructura perimetral (`ACT-01`). | **C / I** | Ricardo Cuero (PO) | Intentos de conexión al puerto TCP `5432` desde VLAN 10 (`10.0.10.0/24`) sin autorización. | `4 × 5 = 20` | **Crítico** | **Mitigar:** Aplicar política de denegación por defecto (*default-deny*), definir una matriz de flujos autorizados entre VLAN y verificar el bloqueo de conexiones no permitidas. (`HU-01`) | `2 × 5 = 10` | En tratamiento |
| **R-02** | Técnico | Debido a bloqueos de puertos UDP, fallas de conectividad o errores en las rutas de transporte, los túneles WireGuard podrían interrumpirse, impidiendo la comunicación entre Buenaventura, Cali y Guapi y afectando la operación de facturación entre sedes. | Túneles VPN (`ACT-03`) y firewalls de las sedes (`ACT-01`, `ACT-02`). | **D** | Ricardo Cuero (PO) | Pérdida del *handshake* de WireGuard durante más de 30 segundos en los túneles `10.255.1.0/30` o `10.255.2.0/30`. | `3 × 5 = 15` | **Alto** | **Mitigar:** Permitir el tráfico UDP requerido en los firewalls y redes de transporte, validar rutas y conectividad entre extremos, configurar los parámetros de mantenimiento de conexión cuando corresponda y supervisar el estado de los túneles. Mantener el cifrado de WireGuard. (`HU-10`) | `1 × 5 = 5` | En tratamiento |
| **R-03** | Técnico | Debido a una exposición inadecuada de las interfaces administrativas o a controles de autenticación insuficientes, un atacante podría obtener credenciales y tomar el control de los firewalls, comprometiendo la seguridad perimetral de la infraestructura. | Firewalls de Buenaventura, Cali y Guapi (`ACT-01`, `ACT-02`). | **C / I** | Ricardo Cuero (PO) | Intentos de acceso SSH o WebGUI desde redes distintas a la VLAN 40 (`10.0.40.0/24`) o intentos de autenticación administrativa sin el segundo factor requerido. | `4 × 5 = 20` | **Crítico** | **Mitigar:** Restringir la administración a la VLAN 40 y a los orígenes autorizados, exigir VPN y MFA para el acceso remoto, aplicar mínimo privilegio y limitar los servicios administrativos expuestos. (`HU-09`, `HU-18`) | `2 × 4 = 8` | En tratamiento |
| **R-04** | Técnico | Debido a una falla de hardware, servicio o configuración de alta disponibilidad, el nodo web activo podría dejar de responder y el nodo de respaldo no asumir correctamente el servicio, interrumpiendo el acceso al Portal de Clientes en la VLAN 30. | Portal de clientes (`ACT-04`). | **D** | José Luis Mosquera (QA) | Ausencia de respuesta HTTP en la dirección virtual `10.0.30.100` o falla en la conmutación entre `WEB1` y `WEB2`. | `3 × 5 = 15` | **Alto** | **Mitigar:** Implementar dos nodos web con Nginx y Keepalived, utilizando una dirección IP virtual para la conmutación activo-respaldo. Verificar la continuidad del servicio ante la falla del nodo activo. (`HU-04`) | `2 × 3 = 6` | En tratamiento |
| **R-05** | Técnico | Debido a fallas físicas de discos, corrupción de datos o respaldos desactualizados, la organización podría perder registros de facturación y configuraciones críticas, dificultando o impidiendo la recuperación de los servicios. | Almacenamiento TrueNAS (`ACT-07`), base de datos (`ACT-05`) y archivos de configuración (`ACT-09`). | **I / D** | José Luis Mosquera (QA) | Alertas de integridad ZFS, degradación del pool, fallas de discos o identificación de respaldos que no contienen las últimas configuraciones y modificaciones autorizadas. | `3 × 5 = 15` | **Alto** | **Mitigar:** Utilizar RAIDZ2 para tolerancia a fallos de discos, checksums y scrub de ZFS para supervisar la integridad, snapshots para recuperación a puntos anteriores y una estrategia de respaldo 3-2-1 con copias independientes. Mantener respaldos actualizados de las configuraciones y realizar pruebas de restauración. Los snapshots solo se consideran inmutables cuando cuentan con mecanismos de protección contra modificación o eliminación. (`HU-02`, `HU-13`, `HU-23`) | `1 × 5 = 5` | En tratamiento |
| **R-06** | Técnico | Debido a modificaciones no autorizadas de archivos críticos o a diferencias horarias entre los equipos, los registros de auditoría podrían perder confiabilidad, dificultando la reconstrucción y el análisis de incidentes de seguridad. | Plataforma de monitoreo y auditoría (`ACT-08`) y archivos de configuración (`ACT-09`). | **I** | Marilin Montes (SM) | Alerta de Wazuh FIM por modificación de archivos supervisados o desviación horaria superior a `500 ms` entre equipos. | `3 × 4 = 12` | **Alto** | **Mitigar:** Centralizar los registros mediante Syslog, sincronizar los relojes mediante NTP y configurar Wazuh FIM para detectar cambios en archivos críticos. Restringir el acceso a los registros centralizados. (`HU-03`, `HU-11`) | `2 × 3 = 6` | En tratamiento |
| **R-07** | Gestión | Debido a la integración de sedes con esquemas de direccionamiento incompatibles o rutas duplicadas, podrían presentarse conflictos de IP y conectividad entre las redes de Buenaventura, Cali y Guapi, retrasando la integración de la infraestructura antes de la sustentación. | Arquitectura y topología de red (`ACT-01`, `ACT-02`, `ACT-03`). | **D** | Ricardo Cuero (PO) | Detección de subredes duplicadas, direcciones IP en conflicto o rutas incompatibles durante la integración de las sedes. | `4 × 4 = 16` | **Alto** | **Evitar:** Mantener un plan de direccionamiento único y documentado, respetar los segmentos definidos para cada sede y congelar la asignación de subredes antes de la integración. Ejecutar pruebas de conectividad y enrutamiento al menos 48 horas antes de la sustentación. (`HU-08`) | `1 × 4 = 4` | Mitigado |
| **R-08** | Gestión | Debido a la disponibilidad limitada de memoria RAM, almacenamiento o capacidad de procesamiento en los equipos anfitriones, la ejecución simultánea de máquinas virtuales y servicios podría degradar el rendimiento del laboratorio y afectar las demostraciones de alta disponibilidad. | Entorno de laboratorio virtualizado y equipos anfitriones. | **D** | José Luis Mosquera (QA) | Uso de memoria RAM superior al `90 %`, saturación de almacenamiento o degradación del rendimiento durante las pruebas de integración y alta disponibilidad. | `4 × 4 = 16` | **Alto** | **Mitigar:** Utilizar Ubuntu Server sin interfaz gráfica cuando corresponda, servicios y contenedores ligeros, discos virtuales dinámicos, almacenamiento externo cuando esté disponible y encendido modular de las máquinas virtuales según las necesidades de cada prueba. (`HU-14`) | `2 × 3 = 6` | En tratamiento |
| **R-09** | Gestión | Debido a dependencias entre las actividades de configuración de red, monitoreo y respaldo, las historias de usuario podrían quedar bloqueadas, retrasando la integración de componentes y el cierre de los entregables del proyecto. | Gestión del proyecto y tablero Scrumban. | **D** | Marilin Montes (SM) | Historia de usuario bloqueada durante más de dos días o acumulación de tareas dependientes sin responsable o solución definida. | `3 × 4 = 12` | **Alto** | **Mitigar:** Identificar dependencias desde la planificación, desacoplar las pruebas que puedan ejecutarse de manera independiente, establecer responsables y aplicar límites WIP para controlar las tareas en curso. (`HU-06`) | `2 × 3 = 6` | En tratamiento |
| **R-10** | Gestión | Debido a prácticas inadecuadas de manejo de información sensible, podrían publicarse accidentalmente contraseñas, llaves privadas, tokens o configuraciones con secretos en el repositorio Git o en capturas del informe, comprometiendo la seguridad de la infraestructura. | Repositorio Git y archivos de configuración (`ACT-09`). | **C** | Marilin Montes (SM) | Detección de credenciales, llaves privadas o tokens en commits, archivos versionados o evidencias compartidas. | `3 × 4 = 12` | **Alto** | **Evitar:** Excluir archivos sensibles mediante `.gitignore`, utilizar configuraciones sanitizadas, revisar los cambios antes de cada commit y aplicar mecanismos de detección de secretos. Si se expone una credencial, revocarla o rotarla inmediatamente. (`HU-12`) | `1 × 4 = 4` | Mitigado |

---

## 3. Resumen de Exposición de Riesgos

| Indicador | Cantidad |
| :--- | :---: |
| Riesgos técnicos | 6 |
| Riesgos de gestión | 4 |
| **Total de riesgos identificados** | **10** |
| Riesgos con exposición inherente crítica (`17–25`) | 2 |
| Riesgos con exposición inherente alta (`10–16`) | 8 |
| Riesgos con exposición residual alta (`10–16`) | 2 |
| Riesgos con exposición residual moderada (`5–9`) | 6 |
| Riesgos con exposición residual baja (`1–4`) | 2 |

---

## 4. Relación entre Riesgos y Pilares CID

| Pilar | Riesgos relacionados | Descripción |
| :--- | :---: | :--- |
| **Confidencialidad (C)** | `R-01`, `R-03`, `R-10` | Acceso no autorizado a información financiera, compromiso de credenciales administrativas y exposición de secretos. |
| **Integridad (I)** | `R-01`, `R-03`, `R-05`, `R-06` | Alteración de registros financieros, configuraciones, respaldos y registros de auditoría. |
| **Disponibilidad (D)** | `R-02`, `R-04`, `R-05`, `R-07`, `R-08`, `R-09` | Interrupción de túneles VPN, servicios web, almacenamiento, conectividad entre sedes y actividades del proyecto. |

*Nota: Un mismo riesgo puede afectar más de un pilar de seguridad, por lo que la clasificación CID no es excluyente.*

---

## 5. Relación con los Activos y las Historias de Usuario

| Riesgo | Activos principales | Historias de usuario relacionadas |
| :--- | :--- | :---: |
| **R-01** | `ACT-01`, `ACT-05` | `HU-01` |
| **R-02** | `ACT-01`, `ACT-02`, `ACT-03` | `HU-10` |
| **R-03** | `ACT-01`, `ACT-02` | `HU-09`, `HU-18` |
| **R-04** | `ACT-04` | `HU-04` |
| **R-05** | `ACT-05`, `ACT-07`, `ACT-09` | `HU-02`, `HU-13`, `HU-23` |
| **R-06** | `ACT-08`, `ACT-09` | `HU-03`, `HU-11` |
| **R-07** | `ACT-01`, `ACT-02`, `ACT-03` | `HU-08` |
| **R-08** | Entorno de laboratorio virtualizado | `HU-14` |
| **R-09** | Gestión del proyecto | `HU-06` |
| **R-10** | `ACT-09` | `HU-12` |

*Nota: Las referencias `HU-18` y `HU-23` corresponden a las historias técnicas adicionales propuestas para la organización del backlog y deben conservar esos identificadores si se mantienen en el tablero.*

---

## 6. Estrategias de Tratamiento

Los riesgos se gestionan mediante cuatro posibles estrategias:

* **Mitigar:** Implementar controles que reduzcan la probabilidad de ocurrencia o el impacto.
* **Evitar:** Modificar la planificación o las condiciones del proyecto para eliminar la causa del riesgo.
* **Transferir:** Trasladar parte de las consecuencias o responsabilidades a un tercero mediante acuerdos o mecanismos formales.
* **Aceptar:** Reconocer la exposición residual cuando se encuentra dentro de los niveles de tolerancia definidos.

Para esta matriz predominan las estrategias de mitigación y prevención, debido a que los riesgos identificados afectan directamente la seguridad, la continuidad de los servicios y la ejecución del proyecto.

---

## 7. Resultado Esperado

El registro permite identificar, valorar y tratar los riesgos técnicos y de gestión asociados a la infraestructura NEXUS. La comparación entre exposición inherente y residual permite reconocer el efecto esperado de los controles implementados y establecer prioridades para el seguimiento del proyecto.

Esta matriz se complementa con el **Inventario de Activos Críticos (`HU-07`)** y la **Matriz de Amenazas y Vulnerabilidades (`HU-16`)**, proporcionando trazabilidad entre los activos, los escenarios de amenaza, los controles de seguridad y las acciones de tratamiento.
