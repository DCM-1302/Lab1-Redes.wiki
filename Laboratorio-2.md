
# Introducción
En la siguiente práctica de administración de redes del segundo corte abordaremos la coexistencia de redes IPv6 y IPv4 en el ámbito empresarial. En esta actividad, se estudiarán los servicios ofrecidos por ambos protocolos, se evaluarán los métodos de migración entre IPv4 e IPv6, se realizará la configuración de dispositivos como routers y switches, y se analizará el tráfico generado durante la simulación.

# Objetivos
* Recordar los conceptos relacionados con redes LAN-WAN y routing IPv6 e IPv4.
* Construir una red empresarial basada en IPv6 e IPv4 utilizando subnetting.
* Configurar servicios de red IPv6 en la red empresarial.
* Implementar métodos de migración.
* Reconocer y configurar los protocolos dinámicos OSPFv2, OSPFv3, EIGRP y EIGRPv6 en las interfaces requeridas para el enrutamiento de paquetes IP dentro de la red empresarial e Internet.
* Configurar el servicio informático basado en HTTP para contenidos Web y el servicio DNS.
* Simular y analizar el flujo de datos del servicio HTTP a través de la red empresarial.
* Sustentar los resultados obtenidos en la práctica por medio de un video.
* Presentar una documentación del desarrollo del laboratorio en Bitbucket/Github.

# Metodologías
El procedimiento inicial, consiste en la creación de la tabla de direcciones IP primero, para luego crear la topología que se va a emplear en Cisco Packet Tracer con base en el diseño del documento. Este diseño usará enrutadores 2811 y conmutadores 2960, junto con la inclusión de servidores, teléfonos IP e impresoras. 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/07ec0c98-adf4-4b2f-92c1-445b50197a39)

## Nuestra topología de Red:
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/f3670711-7bad-4f70-97cd-6f441e66f262)

## Subneteo
El diseño cuenta tanto con espacios en ipv6 como en ipv4. El direccionamiento en ipv6 se hizo con base en las vlans requeridas dentro del documento, las cuales actuarán más que nada dentro de las intranets de Bogotá y Madrid respectivamente:

| VLAN | Descripción |
| --- | --- | 
| aa | 10 Guest(PC 1-3) |
| bb | 20 Internal (PC 2-4) |
| cc | 30 Server-Printer |
| dd | 40 VOIP |
| ee | 50 Native | 

| VLAN | Descripción |
| --- | --- | 
| ff | 10 Guest(PC 5-8) |
| gg | 20 Internal (PC 6-7) |
| hh | 30 Server-Printer |
| ii | 40 VOIP |
| jj | 50 Native | 

Para la intranet de Bogotá se hizo uso del prefijo 2001:1200:A3::/48, el cual se pudo dividir en subredes con base en sus respectivas vlans de la siguiente forma:

Subred | Hosts | Dirección
 --- | --- | ---
Guest | 2 | 2001:1200:A3:10::/64
Internal | 2 | 2001:1200:A3:20::/64
Server-printer | 3 | 2001:1200:A3:30::/64
VOIP | 1 | 2001:1200:A3:40::/64
Native | | 2001:1200:A3:50::/64

A su vez, se hizo un proceso similar la intranet de Madrid, cuyo prefijo es el 2001:1200:B3::/48

Subred | Hosts | Dirección
 --- | --- | ---
Guest | 2 | 2001:1200:B3:10::/64
Internal | 2 | 2001:1200:B3:20::/64
Server-printer | 3 | 2001:1200:B3:30::/64
VOIP | 1 | 2001:1200:B3:40::/64
Native | | 2001:1200:B3:50::/64

Para la ipv4, la cual ocurre más que nada dentro del espacio de internet, se nos dio la dirección 192.0.3.0/24, la cual fue subneteada con base en las conexiones entre cada router como se ve en la siguiente tabla:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/6f3cb9de-2f15-4d09-ad2a-6b9f8f50032b)

## Direccionamiento
Para configurar cada switch se utilizó el comando "configure terminal" para iniciar la configuración. Luego, se crearon las VLANs utilizando el comando "vlan xx" y se nombraron acorde al documento. También se configuraron los puertos del Switch haciendo uso de los comandos "switchport mode trunk/access" y "switchport access vlan xx".

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/7741f60e-d123-4fb7-b0bb-2d247f6573e2)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/cfc06a24-fd2a-4d08-bd79-bf8fc68244b4)

## DHCPv6
Para la asignación de ips se utilizó un servidor DHCPv6. En este se asignaron la GUA y el servidor DNS. Después, se configuraron los PCs para que soliciten automáticamente una dirección ipv6

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/a0057853-68b8-4e97-adfe-fd2830cbfbc8)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/741e3302-d199-4433-b319-0492852444e8)

## Direccionamiento
Después de la configuración de las VLANs se estableció una comunicación entre las intranets creadas. Para la intranet de Bogotá, se hizo uso de un solo router, en el cual se configuraron las VLANs de la intranet haciendo uso de los comandos “ipv6 unicast-routing” para habilitar el uso de ipv6 y “encapsulation dot1q xx” para crear una subinterfaz para cada VLAN, y también permitiendo la comunicación entre ellas.


# Resultados
## Prueba de conectividad:
Método HTTP:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/cfa16bdd-3811-430e-80e6-0e1dedd4a6fe)

Método HTTPS:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/a97904d9-82d3-4ecc-8032-d882784f7cf7)





# 
### Video y Configuraciones
[Config Switches lab2.txt](https://github.com/DCM-1302/Lab1-Redes/files/14891798/Config.Switches.lab2.txt)

[Video](https://youtu.be/TManQRJTgkU?si=SP3dlpMMeUzv_fdS)
