
Server Message Block es un protocolo creado por Microsoft. Sirve para que sus computadoras puedan compartir archivos, impresoras y otros recursos en red. Cuando en una empresa hay carpetas compartidas entre equipos windows, por debajo está SMB.  Su puerto principal es por lo general el 445, sin embargo, versones antiguas ocupan el 139. 

Ahora bien, Microsoft lo hizo propietario, pero en Linux y sistemas Unix necesitaban poder hablar ese “idioma”. Es ahí donde aparece **Samba**, que es una **implementación libre y de código abierto de SMB**. Gracias a Samba, una máquina Linux puede compartir archivos con Windows, y viceversa.

### Enumeración de SMB

**smbmap**

Es una herramienta para enumerar recursos compartidos y permisos. Piensa en ella como un mapa que te dice qué carpetas hay, quién puede entrar y qué permisos tienen.

`smbmap -H 192.168.1.10`

**smbclient**

Mientras smbmap es más de enumeración, **smbclient** te da una especie de “cliente FTP” para interactuar con los recursos compartidos. Con él puedes conectarte, navegar por carpetas, descargar o subir archivos.

Ejemplo para listar recursos en un servidor:

`smbclient -L //192.168.1.10 -U usuario`

**Algunos parámetros clave:**

-L → lista los recursos compartidos disponibles.

-U → usuario y contraseña para autenticación.

-c → ejecutar un comando directamente en el servidor (por ejemplo, ls para listar).