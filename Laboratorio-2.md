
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

## Comunicación entre VLANs
Después de la configuración de las VLANs se estableció una comunicación entre las intranets creadas. Para la intranet de Bogotá, se hizo uso de un solo router, en el cual se configuraron las VLANs de la intranet haciendo uso del comando "ipv6 unicast-routing" para habilitar el uso de ipv6 y los comandos "int fa0/1.xx" "encapsulation dot1q xx" para permitir la comunicación entre ellas.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/0645a7a0-0c13-42f1-baee-4addd266a0e1)

Para la intranet de Madrid se usó fue un switch multicapas. Dentro de este se habilitó la función de enrutamiento y se crearon las VLANs de la intranet. Además de esto, se trunkaron los puertos del switch para habilitar la comunicación entre VLANs.

## Conexión entre redes
Se conectaron las dos redes a través del protocolo OSPF. Utilizando este tanto en los routers cercanos a las intranets como a los representantes de la internet. Utilizamos el comando "int tunnel xx" para crear un túnel ipv6 en la red ipv4 que emplea el internet.

* Intranets

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/eb11b4c2-06fa-4461-999f-9f1298e2a0bd)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/82b83090-ce99-47d8-b4f5-2a2aaae871cf)

* Internet

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/e7f313f6-ee72-48ee-b559-1d57726a3eb2)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/7ef183de-2401-4f94-871e-ee84d06a1348)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/6479b1bf-b686-4dcb-94c4-27ea57ce0fd5)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/31af8948-4686-450c-985f-e5fb58c0cd99)

### Configuración OSPF

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/cb569864-eb0b-4ebf-ae08-b1648ba3bf22)

En cada router, se accede al modo de configuración global usando la Configuración de la terminal.
Se utiliza el comando router ospf [process-id] para configurar OSPF, donde [process-id] es un número único que identifica el proceso OSPF en el router.
Se Asigna un ID de router único utilizando router-id [router-id].
Se Define las redes que ospf anunciará usando network [network-address] [wildcard-mask] area [area-id]. Aquí, [network-address] y [wildcard-mask] se refieren a la dirección de red y la máscara de subred, respectivamente, mientras que [area-id] representa el ID del área ospf.
Si es necesario, se debe de configurar rutas estáticas en cada router con el comando ip route [destination-network] [subnet-mask] [next-hop-address] para alcanzar redes específicas fuera del dominio ospf.
Se verifica la conexión entre los routers ospf utilizando show ip ospf neighbor y asegúrate de que las rutas ospf están en la tabla de enrutamiento con show ip route.
Y finalmente se exporta la configuración ejecutando show running-config en cada router y guarda la salida en un archivo .txt según los requisitos del laboratorio.



## DNS
Para la configuración del servicio DNS se usaron dos servidores que se encuentran en la sección DMZ. Con el DNS Server proveyendo el servicio utilizando la dirección del servidor adyacente, mientras que el otro se encarga de almacenar la página web empresarial y se encuentra dentro de la subred de DNS 

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/f67489b4-bbbc-42a0-b287-5bc80f85469b)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/9da21d42-d493-4792-a7dd-d3c29148c352)

## Access Lists
Para la configuración de los acl se usaron los routers más cercanos a cada intranet, es decir, R1_BOG y el R2_ESP. Utilizando el comando “access-list 100 deny tcp” y “access-list permit tcp” se configuró el acceso al IP del servidor web, permitiendo así la filtración de los paquetes que se envían dependiendo del puerto y tipo de vlan. Además se usó el comando “permit any any” para que el resto de paquetes que no se incluyan en esta regla puedan fluir sin problemas.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/82fcf26c-1bfd-410a-8e58-c4d7e11f1556)



# Resultados y Análisis
**Prueba de conectividad:**
Método HTTP:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/cfa16bdd-3811-430e-80e6-0e1dedd4a6fe)

Método HTTPS:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/a97904d9-82d3-4ecc-8032-d882784f7cf7)

# Respuestas a las preguntas en la sección de procedimiento
¿Qué  método(s)de  asignación  se  deben configurar?  ¿En  qué  terminales  se  deben  configurar  los
servicios requeridos?
* En el contexto de la asignación de direcciones en IPv6, se considera utilizar métodos como DHCPv6 con  el debido “estado” esta elección se fundamenta en la necesidad de especificar manualmente la dirección del servidor DNS y otros parámetros importantes, en lugar de depender únicamente de las capacidades de cálculo del enrutador para esta tarea. Al emplear DHCPv6 con estado, se tiene un mayor control y personalización sobre la configuración de la red, garantizando la correcta asignación de direcciones y la optimización de los recursos disponibles.

¿Dónde se deben ubicar los ACLs?
* Lo más cercano posible al source

¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)
y/o rutas estáticas y redistribución entre protocolos?

* Para establecer la interconexión de VLANs en la red, es necesario configurar los ospf  en el switch y el protocolo MLS (Multilayer Switching) en las interfaces fa0/1-3 o 0/1-2. Además, se implementa el protocolo EIGRP en todos los routers; específicamente, se utiliza EIGRPv6 para IPv6 y la versión estándar de EIGRP para IPv4. Esta elección se basa en la familiaridad y similitud de EIGRP con OSPF en los routers, lo que facilita la configuración y administración de los protocolos de enrutamiento.
* En el caso del MLS que no admite EIGRP, se configura OSPF en este dispositivo para garantizar la conectividad y enrutamiento adecuados dentro de la red. Además, se realiza la redistribución de rutas en el router designado como R2-esp, que actúa como un puente entre los protocolos de enrutamiento IPv4 e IPv6, asegurando una integración efectiva y coherente entre ambos entornos de red.

# Retos
* Durante el desarrollo de las configuraciones de los dispositivos presentes en la topología, se presentó cierta dificultad a la hora de trabajar con el switch número 3560 de capa tres ya que este dispositivo en particular presentó una configuración más complicada debido a las múltiples funcionalidades y papeles que este dispositivo puede aplicar en una topología y de ahí precisamente fue un reto el configurarlo específicamente para que este switch de capa 3 hiciera también funciones de switches de capa 2, vlans, routing capa 2 e ip.

* Otro reto presentado en el desarrollo de esta topología fue con respecto al método de los túneles ya que al principio se presentaron errores en que no se podía transferir un paquete desde ipv4 a ipv6 y a pesar de que la conexión estaba bien aplicada y realizada hubo un error a la hora de digitar los comandos ya que faltaron varias asociaciones en la parte del tunneling con las direcciones ipv6 y esto causaba el mal funcionamiento del paso de los paquetes en ipv6.

# Conclusiones
Para concluir, el manejo de las conexiones ipv4 con ipv6 resultaron exitosas gracias a que se ha implementado el método de subnetting tanto en IPv6 como en IPv4 con el fin de mejorar la administración de direcciones IP en nuestra red. Esta práctica garantiza una asignación más eficiente de direcciones y simplifica la comunicación entre dispositivos ubicados en las sedes y en cada una de las vlans e intranets para garantizar un buen funcionamiento de toda la topología de la red empresarial.

Este ejercicio no solo ha demostrado nuestra capacidad para diseñar y administrar redes empresariales de forma eficiente, sino que también ha resaltado la importancia de adaptarse a las necesidades cambiantes de la empresa y aprovechar las tecnologías más actuales para mejorar la comunicación y la eficiencia operativa. La experiencia adquirida en este laboratorio refuerza nuestra confianza en abordar desafíos similares en entornos empresariales futuros, manteniendo un enfoque proactivo y orientado a resultados.

# Referencias
* cisco, “Implementing Tunneling for IPv6”, April 18, 2012, Implementing Tunneling for IPv6  [Support] - Cisco Systems  (última navegacion 27 de marzo de 2024)

* Cisco press, “IPv6 Translation and Tunneling Technologies”, Jun 26, 2013, [IPv6 Translation and Tunneling Technologies > | Cisco Press](https://www.ciscopress.com/articles/article.asp?p=2104947) (ultima navegacion 24 de marzo de 2024)

* Steven Urbani, "Tunneling Router ipv6 To ipv4 With Packet Tracer," YouTube, [Online]. Available: https://www.youtube.com/watch?v=QhaXHiO5G3Y. (último acceso 26 de marzo del 2024)

* Cisco press, “Manually Configured IPv6 over IPv4 Tunnels”, date: unknown, [Manually Configured IPv6 over IPv4 Tunnels (cisco.com)](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/xe-3s/ir-xe-3s-book/ip6-man-tunls-xe.pdf)  (ultima navegacion 24 de marzo de 2024)

* Anonimo “Labs: Configuring 6to4 Tunnels”, date: unknown, [Zadani_Route_Lab_2015-11-26.pdf (muni.cz)](https://is.muni.cz/el/1433/podzim2015/PV244/um/59277800/Zadani_Route_Lab_2015-11-26.pdf) (ultima navegacion 2 de abril de 2024)

# 
### Video y Configuraciones
[Config Switches lab2.txt](https://github.com/DCM-1302/Lab1-Redes/files/14891798/Config.Switches.lab2.txt)

[Video](https://youtu.be/TManQRJTgkU?si=SP3dlpMMeUzv_fdS)
