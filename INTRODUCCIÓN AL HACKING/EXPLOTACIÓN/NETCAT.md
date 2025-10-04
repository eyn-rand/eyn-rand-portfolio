---

---
-----
- tags : #netcat #herramienta #redes #shells #reverseshells #forwardshells #bindshells 
----

##### QUÉ ES?

Netcat es una de las herramientas de red más usadas y versatiles que podemos encontrar. Dentro del mundo del Hacking es considerada la "nava suiza" de las redes. 

Es una herramienta que permite escribir y leer datos a través de conexiones de red usando protocolos TCP o UDP, actúa tanto como cliente como servidor. 

**CLIENTE**
Cuando este es el que se conecta a un puerto remoto
**SERVIDOR**
Cuando este esta en escucha esperando una conexión. 

-----

##### FUNCIONALIDADES

**1. Conexión a puertos**

```bash
nc 192.168.1.10 80
```

Esto nos intentará conectar al puerto 80 de la ip indicada. 

**2. Escucha de puertos**

```bash
nc -lvnp 443
#-l = listen
#-v = verbose
#-n = evita resolución DNS
#-p = puerto de escucha
```

Est abre el puerto 443 del equipo y lo pone en escucha esperando conexiones entrantes

 **3. Escaneo de puertos**

```bash
nc -zv 192.168.1.10 20-1000
```

Esto prueba todos los puertos del 20-1000 e informa cuales responde
