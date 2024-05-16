# Introducción
En la siguiente práctica de administración de redes del último corte abordaremos la seguridad de redes IPv6 y IPv4 en el ámbito empresarial. En esta actividad, se estudiarán los servicios ofrecidos para la protección de red, se realizará la configuración de dispositivos como routers y switches, y se analizará el tráfico generado durante la simulación.

# Objetivos
* Recordar los conceptos relacionados con redes LAN-WAN y routing IPv6 e IPv4.
* Construir una red empresarial basada en IPv6 e IPv4 utilizando subnetting.
* Configurar servicios de red IPv6 stateless DHCPv6, SLAAC, ACL en la red empresarial.
* Implementar los métodos de migración Dual Stack y Tunneling (VPN IPsec).
* Reconocer  y  configurar  los  protocolos  dinámicos  OSPFv2,  OSPFv3,  EIGRP  y  EIGRPv6  en  las  interfaces requeridas para el enrutamiento de paquetes IP dentro la red empresarial e Internet.
* Configurar el servicio informático basado en HTTP para contenidos Web y el servicio DNS.
* Configurar los servicios informáticos para la gestión de redes SNMP.
* Analizar el flujo de datos de los servicios HTTP, DNS y SNMP a través de la red empresarial.
* Explicar el paradigma de redes SDN y su diferencia con el paradigma tradicional.
* Emular una red empresarial en el emulador SDN Mininet.
* Sustentar los resultados obtenidos en la práctica por medio de un video.
* Presentar una documentación del desarrollo del laboratorio en Bitbucket/github.

# Metodología
El procedimiento inicial se hace modificando la topología creada en el Laboratorio 2, a la cual se le añadirán los protocolos de seguridad indicados. La 
topología se generará en las plataformas Cisco Packet Tracer y Mininet. Este diseño usará enrutadores 2811 y conmutadores 2960, junto con la inclusión de servidores, teléfonos IP e impresoras. 

## Topología
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/7c907a08-af84-45eb-8e9d-5d4595c3dd25)

## Servidor SNMP
Para configurar el protocolo SNMP dentro de cada intranet, se usaron los switches más cercanos a la conexión a internet. Esto se hizo a través de los comandos "snmp-server community xxx ro" y "snmp-server community xxx rw" para poder activar un canal tanto de lectura como de  lectura como de escritura.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/10b84652-fa7a-4481-a4de-69e9cd1fd42b)

## Access List
Para la configuración de los acl se usaron los routers más cercanos a cada intranet, es decir, R1_BOG y el R2_ESP. Utilizando el comando “access-list 100 deny tcp” y “access-list permit tcp” se configuró el acceso al IP del servidor web, permitiendo así la filtración de los paquetes que se envían dependiendo del puerto y tipo de vlan. Además se usó el comando “permit any any” para que el resto de paquetes que no se incluyan en esta regla puedan fluir sin problemas. Además de eso se añadió el comando  "deny udp" para poder restringir el acceso de vlans ajenas al servidor SNMP

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/e74a3550-72cd-487b-9a8d-75f93ff61ccf)

## VPN
Para asegurar la seguridad de la red, más allá del servicio OSPF, se creó una VPN entre las dos intranets. Primero se utilizó el protocolo ISAKMP, haciendo uso del comando "crypto isakmp policy 10" para generar y gestionar las llaves entre los dos routers. Además de esto, se añadieron las específicaciones "encryption" y "hash" para activar los protocolos de encriptación AES y MD5 respectivamente, con los cuales se puede asegurar la integridad y autenticación de los paquetes.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/53a2a011-00d9-4015-8e2d-adc42a44a852)

Luego se usó el protocolo IPsec para generar el propio protocolo de encriptación dentro de los routers. Esto se hizo usando los comandos "crypto ipsec transform-set" y "crypto map"

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/3da7c865-06e7-45f8-9046-4398984e4cd5)


# Parte 2
[Escrito](https://github.com/DCM-1302/Lab1-Redes/files/15330029/Las.redes.definidas.por.software.escrito.docx)


# Resultados
### Conectividad:
HTTP:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/b7600b00-7313-4aef-ab25-2b71d6c3ca1f)

HTTPS:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/063d3e98-198b-429b-a55c-8346c9cd1376)
### SNMP:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/c58cfba1-dbee-4524-aa6c-1007cdc7600f)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/840c9bd7-2c41-4eee-80ca-f9cddcb28755)


# Retos
* Los principales retos que se presentaron a la hora de implementar la seguridad en la topología de red empresarial primeramente consistían en la implementación de las comunidades y de las listas de acceso para estas mismas junto con los comandos para dar o denegar los permisos dentro de cada vlan intranet tanto para intranet BOG e intranet MAD ya que principalmente  había que plantear unos protocolos relacionados a los get y set  y estos protocolos había que utilizar varios comandos de encriptación complejos y de autenticidad para validar cada una de las pcs en la topología para cada intranet y así impedir más tráfico de red de la vlan vecina a la otra.

* Otro de los retos presentados sucedió a la hora de trabajar con las obtenciones de las variables ya que se tuvo que hacer una investigación para la configuración en cada router que permitiera interconectar los mensajes además de permitirle observar cada característica de cada dispositivo que se encuentre conectado a esa respectiva VLan así como ver sus parametros de conexion, direccionamiento ip, hora de conexión y el tiempo que lleva encendido el dispositivo de ese usuario.

# Conclusiones
Para concluir, el manejo de la seguridad en una red empresarial ha resultado siendo un éxito. Esto gracias a que se ha implementado un servidor SNMP para poder gestionar las intranets además de la creación de una vpn con criptografía entre las dos intranets. Esta práctica garantiza poder asegurar mejor la integridad de los paquetes que se envíen entre vlans, además de eso mejora el proceso de autenticación de esos paquetes.

Primeramente para la parte 1 de esta práctica es necesario mencionar que  en el desarrollo de esta práctica se permitía vincular todo concepto básico desde las bases de las redes de telecomunicaciones hasta lo visto relacionado a los conceptos de ciberseguridad a la vez que esta práctica nos permite tener una visión más amplia de que la seguridad en las redes corporales requieren más que una simple configuración en un solo dispositivo y que además, en esta práctica se resalto mucho la importancia de proteger nuestra información y de cómo es que no siempre estamos incluso gestionando nuestra misma red de hogar de forma inadecuada o de precauciones a tener en cuenta de cómo ciertos peligros en la red pueden afectarnos en distintas redes públicas.

Refiriéndonos a la segunda parte de la práctica en el software de mininet pudimos comprender una metodología completamente distinta a la hora de trabajar con las redes informáticas ya que se sintió como una experiencia única como si vinculamos los conceptos aprendidos en programación y materias relacionadas a bases de datos con los conceptos aprendidos en redes y comunicación de datos y administración de redes, a la vez que con el software mynet las configuraciones de red se pueden realizar de forma más dinámica y eficiente sin la necesidad de la dependencia a la hora de hacer la respectiva revisión de cada dispositivo en una topología de red en el caso del software de cisco packet tracer.


# Referencias
* Miguel Barrera Pérez, Neider Serrato Losada, Elisa Rojas, Giovani Mancilla Gaona, (2019), ESTADO DEL ARTE EN REDES DEFINIDAS POR SOFTWARE (SDN),
https://repository.udistrital.edu.co/bitstream/handle/11349/15613/BarreraPerezMiguelAngel2018.pdf?sequence=1
* Diego R. Rodríguez Herlein, Carlos A. Talay, Claudia N. González, (2020), Explorando las redes definidas por software (SDN),
https://sedici.unlp.edu.ar/bitstream/handle/10915/103546/Documento_completo.pdf?sequence=1
* Luis Miguel Amaya Fariño, Juan Fernando Arroyo Pizarro, Mónica Jaramillo Infante, Alfredo Tumbaco Reyes, Bolívar Mendoza Morán, (2022), SDN Redes Definidas por Software usando MiniNet,
http://scielo.senescyt.gob.ec/scielo.php?pid=S1390-76972022000200048&script=sci_arttext
* B. Valencia, S. Santacruz, L.Y. Becerra y J.J. Padilla, (2021), Mininet: una herramienta versátil para emulación y prototipado de Redes Definidas por Software,
http://www.scielo.org.co/scielo.php?pid=s1909-83672015000100009&script=sci_arttext


### Video y configuraciones
[Config Switches final.txt](https://github.com/DCM-1302/Lab1-Redes/files/15327972/Config.Switches.final.txt)

[Video](https://youtu.be/mYAuxIzt6Mg?si=AbwAJY4u5sNpl6Bg)

[mininet](https://github.com/DCM-1302/Lab1-Redes/files/15329471/mininet.lab3.redes.txt)

