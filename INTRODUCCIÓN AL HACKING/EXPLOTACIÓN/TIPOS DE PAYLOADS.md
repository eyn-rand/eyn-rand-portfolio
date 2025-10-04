
---
- Tags: #payloads #explotación #shells
---

##### QUÉ ES UN PAYLOAD?

Un **payload** ó “carga útil” es **el código o programa que se ejecuta en la máquina víctima** y que realiza la acción que quiere el atacante: abrir una shell, crear un usuario, robar archivos, tomar capturas, etc.

##### PAYLOAD STAGED

Básicamente el payload se entrega en 2 partes, es decir se manda dividido. Primero se ejecuta un stager en la víctima, después el mismo stager hace callback, es decir, se conecta al atacante y pide que se le envíe la parte grande el payload... por ejemplo [[Meterpreter]].

El stager es un pequeño fragmento de código o pequeño ejecutable cuya misión es establecer la conexión entre Víctima y Hacker. Para posteriormente Recibir/Descargar el payload completo (stage)
Se usa stage si s tiene restricción de espacio, ej.. shellcode reducido. 

-----

##### PAYLOAD STAGELESS

Todo el payload viene en un único blob / linea. Se entrega y se ejecuta todo de una vez. Es más simple y más fiable. No depende de Segundas transferencias. Es más detectable por Firewalls. 

Se usa cuándo se necesita máxima fiabilidad por ejemplo, si no se puede depender de otra conexión, o cuando no se permiten descargas adicionales, o para evitar problemas con IDS. 

---
##### CÓMO CREARLOS

Para crear los difetentes tipos de payloads podemos utilizar una famosa herramienta implementada por [[Metasploit]] que es [[Msfvenom]]


