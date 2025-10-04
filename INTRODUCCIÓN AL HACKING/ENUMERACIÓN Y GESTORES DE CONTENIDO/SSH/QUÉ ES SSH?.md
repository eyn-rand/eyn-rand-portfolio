SSH es un protocolo seguro de administración remota que reemplaza a Telnet porque cifra toda la comunicación (credenciales, comandos y resultados). Funciona por defecto en el puerto 22 TCP.

Cuando conectamos a un servidor SSH, lo primero que vemos es el **banner de versión**, por ejemplo:

**SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5**

El reconocimiento en Pentesteting en materia del servicio SSH es fundamental. 
El reconocimiento de SSH se centra en 3 cosas.

1. Identificar versión y SO a partir del banner. 
2. Revisar algoritmos de cifrado y autenticación
3. Probar autenticación

Para el reconocimiento también podemos emplear nmap y al igual intentar ataques de fuerza bruta. 


