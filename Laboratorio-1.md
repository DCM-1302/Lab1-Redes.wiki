# Introducción
Las redes son de las infraestructuras más relevantes en la era actual. Esto debido a como han sido de vital importancia para las comunicaciones y la información en la época moderna. Siendo el protocolo IPv4, a pesar de estarse desfasando con el avance de la tecnología, uno de los aspectos más relevantes para el flujo de datos y comunicación dentro de las redes. En este laboratorio se planea abordar varios conceptos relevantes a la configuración haciendo uso de IPv4, incluyendo el uso de servicios como el DHCP y comprender su uso para el desarrollo de una red confiable. 

# Objetivos
* Recordar los conceptos relacionados con redes LAN e IPv4.
* Construir redes LAN-WAN basadas en IPv4 utilizando subnetting-VLSM.
* Configurar los servicios IPv4 DHCP, NAT y ACL en redes LAN construidas.
* Reconocer  y  configurar el  protocolo  de  enrutamiento EIGRP/OSPF en  las  interfaces  requeridas  para  el enrutamiento de paquetes IP dentro las redes WAN.
* Configurar el servicio informático basado en HTTP para contenidos Weby el servicio DNS.
* Simular y analizar el flujo de datos del servicio HTTP a través de la red empresarial.
* Sustentar los resultados obtenidos en la práctica por medio de un video.
* Presentar una documentación del desarrollo del laboratorio en Bitbucket/github.

# 1)	Síntesis de la metodología seguida para el montaje:
Para este procedimiento, se creó una tabla de direccionamiento con base en las especificaciones dadas en el documento, haciendo uso de Subneteo sobre todo para las intranets, ya que hacen uso de VLANs. Después se hizo uso del programa Cisco Packet Tracer para simular el montaje y configuración que se pedían. Para esta simulación, se usó el modelo 2811 para los routers y 2960 para los switches.

## A. Montaje de la topología en cisco packet tracer:
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/61c44d58-171f-40af-a2de-2f666617599e)


## B. Configuración del direccionamiento ip para los dispositivos vinculados a la red empresarial:
En esta fase, se accedió a cada switch y se utilizó el comando “configure terminal” para configurarlos. Se les configuró la seguridad y encriptación de contraseñas, además de configurarse las VLANs para cada intranet haciendo uso del comando correspondiente dentro del switch y se les asignó la IP correspondiente con la tabla de Subneteo.

### Switch Bogotá:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/3e5e08ab-987e-49a8-aead-e50620f26bc6)

Después de la configuración de las VLANs se estableció una comunicación entre las intranets creadas. Para la intranet de Bogotá, se hizo uso de un solo router, en el cual se configuraron las VLANs de la intranet haciendo uso de los comandos “interface fa0/0.x” y “encapsulation dot1q xx” para crear una subinterfaz para cada VLAN, y también permitiendo la comunicación entre ellas.

Para la intranet de Madrid se usó fue un switch multicapas. Dentro de este se habilitó la función de enrutamiento y se crearon las VLANs de la intranet. Además de esto, se trunkaron los puertos del switch para habilitar la comunicación entre VLANs.


### Swicth Madrid:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/302f0c19-6eaf-4984-b51d-56687f71599d)


### Router 2 España:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/398179ee-f6c2-4486-9597-80fcaf5fba16)

 
### Isp España:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/4e37aac1-111b-44cc-8505-ac37bf5a6c95)
 

### Isp FL

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/6fc67895-6564-41ed-93be-e969d297a45c)

 
## C. Configuración de servicios

### DNS:
Para la configuración del servicio DNS se usó el servidor que se encuentra en la sección DMZ, utilizando la dirección IP del servidor de web adjacente para el dominio de la página web.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/12755edc-d314-4b51-994b-a5e9b58c6df2)

 
### Web:
Se utilizó el llamado servidor de web dentro de la subred DMZ para almacenar dentro la página web de la empresa, la cual será distribuida con ayuda del servidor DNS.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/027670ef-2e3e-456d-8644-51c241d3f2bf)


![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/4f360f84-ed73-4dac-9721-2b6ebb525144)

 
### DHCP:
Para la asignación de las direcciones IP dentro de los dispositivos se usó el direccionamiento dinámico a través del servicio DHCP. En este simplemente se configuraron los parámetros de cada subred y se les asignó a su correspondiente VLAN. Gracias a esto se simplificó el direccionamiento de cada dispositivo y se garantizó su acceso al servidor DNS.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/80f27915-e826-4858-a687-6b51fa99e327)


### Configuración de telefonía, (servicio extra):

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/7f6510f3-4ae0-4b3b-9e9e-51c92ae2cf5e)
 

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/bd8cd3b0-ab52-42ff-9c2f-bf0f1bea4aad)


![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/5a40e188-98f5-458e-9402-2cc314a0e815)


### Proceso de Enrutamiento (routing):

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/dc63ec3d-bd31-480d-ab3b-860cb3c865d6)
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/d409319a-e029-4f1a-bc7e-48fb769902aa)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/9258cc35-fcc4-4bd2-b633-5ed8dfb308cd)


### Configuración de tunnel GRE:
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/e48f4823-3562-43fb-ac3a-22144e3e0d20)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/5327aaa9-f015-4294-9cda-82d1ef720b98)


### Configuración de PAT:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/5c0dc089-2cae-472b-b6e8-e842400f4299)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/5799b93c-2b44-4525-b21d-db42cd6f8040)
 

 

# 2 y 4) Resultados de configuración y verificación de funcionamiento de la topología:

### Prueba de conectividad:

Acceso al servidor web por método HTTP:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/583c0d2e-76dd-48f5-ab47-4a3a743e432c)

 
### Acceso al servidor web por método HTTPS:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/238a092d-995e-4eb3-b762-af906590dbd8)

 
### Access list:
Para configurar del Access list, se usaron los switches R1_BOG y R2_ESP, ya que son los switches más cercanos a cada intranet. Utilizando el comando “access-list 100 deny tcp” y “access-list permit tcp” se configuró el acceso al IP del servidor web, permitiendo así que solo las VLANs de invitado sean capaces de permitir paquetes a través del puerto 80 y viceversa con la VLAN interna. Además se usó el comando “permit any any” para que el resto de paquetes que no se incluyan en esta regla puedan fluir sin problemas. 

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/6cc2beda-bc21-4776-89ff-f4b4cc325f12)

 
# 3 y 4)Respuestas a las preguntas formuladas en la sección de procedimiento:

¿Se requiere asignación dinámica y/o estática? ¿Dónde? ¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?
Respuesta:
- el direccionamiento ip para los hosts se realizan de manera dinámica (asignación por dhcp), los pool para cada sub red están configurados en el servidor dhcp.(Cisco, August 20, 2014, IP Addressing: NAT Configuration Guide, Cisco IOS Release 15M&T)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/1b181276-9ff5-473d-a130-f3c5959b0254)


La salida a internet se está realizando por pat (port address translation), es decir todos los dispositivos salen solo por una ip pública. NAT se configura en los enlaces wan de los dispositivos de borde.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/ec4da3ca-5830-498b-8811-4ffec71f222d)

 
Los servicios que tenemos en la topología son WEB, DNS Y DHCP.
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/11137bbc-b87b-4fdb-9ceb-61fad75b13b3)


### Access Lists. ¿Dónde se deben ubicar los ACLs?

Respuesta:
- Las ACL dentro de la topologia de red empresarial se aplicaron en los routers de RL_BOG y R2_ESP. (Cisco, noviembre 30, Configure and Filter IP Access Lists (https://www.cisco.com/en/US/docs/ios/12_2/switch/configuration/guide/xcfmsc_external_docbase_0900e4b180753c28_4container_external_docbase_0900e4b18088695e.html, Configuring Multilayer Switching)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/7faa9152-0429-497e-9716-2877988ffeaa)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/33a631a0-51c3-4e63-bead-8efd6eb0d3a9)

 
### Enlace “Trunks”, IEEE 802.1q. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP) y/o rutas estáticas?

Respuesta:
- Los enlaces TRUNK de deben configurar en los SWITCH Y la encapsulación 802.1Q en los routers para crear las SUB-INTERFACES o también en los SWITCH CAPA 3 y las interfaces TRUNK deben hacer la encapsulación.

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/58c2c696-2e09-4a55-87f7-f58c1e5e09a9)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/2412dd29-0c33-44e9-a059-bdfb87f19476)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/3f721339-9bd3-420a-bacd-0608ac985fd8)

En enrutamiento usado en la parte de la WAN y los ISP ES OSPF Y en las INTRANET tanto en MADRID Y BOGOTA es EIGRP Y STATIC.

### WAN:

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/0c46e77c-45ad-42fa-8c63-0ffdde5525ad)
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/a0f3ff8f-6fc4-4c2e-af18-525f6d7dc784)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/b22d970b-d66b-4e8c-b8f6-38464906de51)

 
### INTRANET STATIC:
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/1337430a-a66a-4d4e-addb-37708d54dd4a)


### INTRANET EIGRP:
 
![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/e8e185e8-b562-4f45-9ea0-e03148d12245)

![image](https://github.com/DCM-1302/Lab1-Redes/assets/124814673/cd113096-b5e6-4f6b-a239-b22489af8f0b)

 


# 5). Retos
 
Uno de los mayores retos que se presentó a la hora de crear la topografía fue la configuración del MLSW, con el cual al inicio los paquetes enviados desde la red Madrid no podían volver correctamente. Esto fue debido a que esta fue la primera vez operando el dispositivo. Otro de los obstáculos que se tuvieron dentro de la elaboración de esta práctica fue extender el servidor DHCP hacia la intranet de Madrid, esto debido a dificultades que se tuvieron a la hora de truncar las VLANS en la intranet de Madrid.

# 6). Conclusiones

Para concluir, se puede ver cómo, al crear un Access list, el flujo de datos hace que, si proviene del puerto negado, hace que el paquete no pueda acceder al pc, haciendo que este se quede esperando información hasta que finalmente crea un timeout en el servidor.

# Referencias:
•	https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html#req
•	https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/15-mt/nat-15-mt-book/iadnat-addr-consv.html
•	https://www.cisco.com/en/US/docs/ios/12_2/switch/configuration/guide/xcfmsc_external_docbase_0900e4b180753c28_4container_external_docbase_0900e4b18088695e.html 

