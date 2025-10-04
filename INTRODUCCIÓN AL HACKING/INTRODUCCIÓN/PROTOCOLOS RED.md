

# **QUÉ SON LOS PROTOCOLOS DE RED?**

Los **protocolos de red** como **TCP** y **UDP** son **reglas o estándares que permiten la comunicación entre dispositivos** en una red (como Internet). Estos protocolos definen **cómo se deben enviar, recibir y estructurar los datos** para que lleguen correctamente de un punto A a un punto B.

# **QUÉ SON LOS PUERTOS Y SERVICIOS?**

Un **puerto** es como una "puerta virtual" a través de la cual un equipo se comunica con otros en la red. Cada puerto está asociado a un **número del 0 al 65535** y permite identificar servicios específicos que corren en un sistema.

Los **servicios** son programas que se ejecutan en una máquina y **escuchan** en uno o varios puertos para aceptar conexiones de red.

**Relación con IP:**

- La **IP** identifica al **dispositivo**.
- El **puerto** identifica al **servicio**.

Por ejemplo:  
`192.168.1.10:22` → máquina `192.168.1.10`, puerto `22` (SSH)

#  PROTOCOLO TCP


El protocolo TCP (Transmission Control Protocol), está orientado a la conexión con una entrega de datos confiable. 

El TCP emplea algo crucial llamado "Threeway handshake", es un procedimiento utilizado para establecer una conexión entre 2 dispositivos. 

![[Pasted image 20250804105344.png]]
PUERTOS TCP MÁS COMUNES:

- 21: **FTP** (File Transfer Protocol) – permite la transferencia de archivos entre sistemas.
- 22: **SSH** (Secure Shell) – un protocolo de red seguro que permite a los usuarios conectarse y administrar sistemas de forma remota.
- 23: **Telnet** – un protocolo utilizado para la conexión remota a dispositivos de red.
- 25: **SMTP** - (Simple Mail Transfer Protocol) Es un protocolo de red utilizado en el envío y recepción de correos
- 80: **HTTP** (Hypertext Transfer Protocol) – el protocolo que se utiliza para la transferencia de datos en la World Wide Web.
- 443: **HTTPS** (Hypertext Transfer Protocol Secure) – la versión segura de HTTP, que utiliza encriptación SSL/TLS para proteger las comunicaciones web.
- 110: **POP3** (Post Office Protocol v.3) - Es un protocolo estandar para recibir correos electrónicos desde un servidor. Normalmente se eliminan los correos una vez que se peticionaron. 
- 139,445: **SMB** (Server Message Block) - Es un protocolo de red que permite compartir archivos,impresoras y otros recursos entre computadoras.

# **PROTOCOLO UDP**

El protocolo UDP (User Datagram Protocol), es un protocolo no orientado a la conexión por lo cual no garantiza la entrega total de datos. Este se usa principalmente en Juegos Online, Streaming, etc. 

![[Pasted image 20250804105407.png]]
PUERTOS MÁS COMUNES:

- 53: **DNS** (Domain Name System) – un sistema que traduce nombres de dominio en direcciones IP.
- 67/68: **DHCP** (Dynamic Host Configuration Protocol) – un protocolo utilizado para asignar direcciones IP y otros parámetros de configuración a los dispositivos en una red.
- 69: **TFTP** (Trivial File Transfer Protocol) – un protocolo simple utilizado para transferir archivos entre dispositivos en una red.
- 123: **NTP** (Network Time Protocol) – un protocolo utilizado para sincronizar los relojes de los dispositivos en una red.
- 161: **SNMP** (Simple Network Management Protocol) – un protocolo utilizado para administrar y supervisar dispositivos en una red.


