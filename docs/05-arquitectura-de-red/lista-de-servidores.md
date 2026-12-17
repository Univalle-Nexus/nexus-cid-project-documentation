1. pfSense activo y VPN (NO VLAN)
2. pfSense pasivo (NO VLAN)
3. Servidor DNS primario (VLAN 20)
4. Servidor DNS secundario & Servidor DHCP principal (VLAN 20)
5. Servidor TrueNAS & LDAP (VLAN 20)
6. Servidor de respaldos (VLAN 40)
7. Servidor de base de datos primaria (VLAN 20)
8. Servidor de base de datos réplica (VLAN 20)
9. Servidor web 1 (VLAN 30)
10. Servidor web 2 (VLAN 30)
11. Servidor de correo corporativo & Servidor balanceador de carga (VLAN 30) 
12. Servidor de monitoreo (Nagios o Zabbix) (VLAN 40)
13. Servidor de autoridad certificadora (CA) & Servidor de autenticación MFA (VLAN 40)

VLANs
VLAN 10 USUARIOS
VLAN 20 SERVIDORES
VLAN 30 DMZ
VLAN 40 ADMIN
