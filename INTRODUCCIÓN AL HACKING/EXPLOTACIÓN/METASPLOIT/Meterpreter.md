
---
- Tags: #herramienta #payloads #Metasploit #shell 
##### QUÉ ES?
Es un payload avanzado que forma parte de Metasploit

Es una shell interactiva (conexión remota).
No es una shell como /bin/bash o cmd.exe, es un payload en memoria, no se escribe en disco, por lo cuál es más sigiloso.
Se carga de manera dinámica y puede extendese con módulos.

---
##### VENTAJAS

Evasión : Ya que no toca discos y corre en memoria, muchos antivirus lo detectan menos. 

Extensilbe : Se pueden cargar más módulos sin tener que explotar otra vez (keylogger, webcam, screenshot, livescreen)

Potente : Tiene funciones de post explotación. 