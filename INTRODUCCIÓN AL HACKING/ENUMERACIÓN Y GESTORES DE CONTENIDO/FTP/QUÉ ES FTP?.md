
----
- Tags : #protocolo #transferencia #tcp #puerto-21 
##### Qué es??

FTP (File Transfer Protocol) es un protocolo de red que permite transferir archivos entre computadoras a través de una red TCP/IP.

Funciona normalmente en puertos 20 (datos) y 21 (control).

Es un protocolo antiguo y poco seguro, ya que las credenciales (usuario y contraseña) se envían en texto plano, lo que lo hace vulnerable a sniffing y ataques de fuerza bruta.

**Tipos de FTP:**

- FTP estándar: Sin cifrado, inseguro.

- FTPS: FTP con SSL/TLS.

- SFTP: FTP sobre SSH (completamente diferente, seguro).
----
##### Reconocimiento:

Cuando hacemos reconocimiento en FTP el objetivo como pentester será recopilar información que nos ayude a identificar posibles vulnerabilidades. 

Las posibles vulnerabilidades a identificar son:

**Identificación del servidor y versión:** Esto lo podemos realizar con nmap

**Enumeración de usuarios:** Algunos servidores permiten probar usuarios sin contraseña, y podemos ocupar ataques de fuerza bruta con hydra, medusa, etc...

**Revisión de permisos de archivos**:

Una vez conectados, podemos listar directorios con ls o dir.
Verificar si hay archivos sensibles accesibles sin autenticación.

Ocupamos HYDRA para ataque de fuerza bruta...

----
### PRACTICA

[Práctica FTP con usuario](https://github.com/garethflowers/docker-ftp-server) 

[Práctica FTP annonymous](https://github.com/metabrainz/docker-anon-ftp)

