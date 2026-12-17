# WEB1 / WEB2 — Portal Web en Alta Disponibilidad (DMZ)

Clúster web activo-pasivo en la VLAN 30 (CID-WEB1: 10.0.30.5 MASTER, CID-WEB2: 10.0.30.6 BACKUP, VIP 10.0.30.10).

## Configuración Principal
* **Keepalived (VRRP id 30):** WEB1 prioridad 150, WEB2 prioridad 100, health check /healthz.
* **Nginx (HTTPS 443):** Redirección HTTP→HTTPS con certificado de CA interna.
* **Almacenamiento compartido:** Montaje **NFSv4.2** desde TrueNAS (10.0.20.7:/mnt/pool-cid/web).
* **Failover verificado:** Conmutación de VIP en 1,59 s (66/66 HTTP 200) y retorno en 4,1 s con contenido intacto.

## Límites Declarados
* Alertas abiertas en Nagios para WEB2 (HTTPS WARNING y NFS CRITICAL).



## Diagrama: 01 ha web keepalived
![01 ha web keepalived](01_ha_web_keepalived.png)

