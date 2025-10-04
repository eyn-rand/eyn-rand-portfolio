
**DIRECTORIO ROOT/RAÍZ**

El directorio Raiz es el directorio principal del sistema, simbolizado por " / ", desde este directorio se van a ramificar el resto. 

**DIRECTORIO /BIN**

Es un directorio estático y compartible en el que se almacenan archivos binarios/ejecutables necesarios para el funcionamiento del sistema. Estos ejecutables son a nivel sistema es decir, los puede usar cualquier usuario del SO. 


**DIRECTORIO /BOOT**

Es un directorio estático no compartible que contiene todos los archivos necesarios para el arranque del equipo, excepto los archivos de configuración. El Kernel y el gestor de arranque grub, se almacenan ahí. 

**DIRECTORIO /DEV**

El sistema operativo de Gnu-Linux trata los dispositivos de hardware como si fueran un archivo. Estos archivos que representan a nuestros dispositivos hardware se hallan en /dev. 

-cdrom
-sda --> El DD sata
-audio --> Tarjeta de sonido
-psaux --> puerto PS/2
-Ipx --> impresora
-fd0 --> disquetera

**DIRECTORIO /ETC**

Es un directorio estático que contiene archivos de configuración del SO. lEn el también tenemos arvhivos de configuración para controlar el funcionamiento de diversos programas.
En este directorio podemos encontrar 2 archivos de mucha importancia **/etc/shadow, /etc/passwd**
Algunos de los archivos de configuración pueden ser sustituidos o complementados por archivos ubicados en nuestra carpeta personal (/home/).

**DIRECTORIO /HOME**

Es un directorio variable y compartible. Este directorio está destinado a alojar todos los archivos personales de los distintos usuarios del sistema operativo a excepción del usuario root. 

**DIRECTORIO /LIB**

Es un directorio estático y que puede ser compartible. Este directorio contiene bibliotecas compartidas que son necesarias para arrancar los ejecutables que se almacenan en los directorios /bin y /sbin. Contiene librerías del kernel

**DIRECTORIO /MNT**

Este direcotio tiene la finlaidad de albergar puntos de montaje de los distintos dispositivos de almacenamiento, por ejemplo, discos duros externos, particiones de unidades externas, etc. 

**DIRECTORIO /MEDIA**

La función del directorio /media es similar a la del directorio /mnt. Este directorio contiene los puntos de montaje de medios extraíbles de almacenamiento. Por ejemplo, memorias usb, lectores CD-ROM, Unidades de disquete, etc. 

**DIRECTORIO /OPT**

El contenido de este directorio es estático y compartible. La función de este directorio es almacenar programas que no vienen con nuesto SO. Por ejemplo, spotify, google chrome, teamviewer, discord, teams,zoom, etc.

**DIRECTORIO /PROC**

Este es un sistema de archivos virtual. Este sistema de archivos nos proporciona información acerca de los procesos y aplicaciones que se ejecutan en el sistema. Básicamente son listas de eventos que se crean cuando se ejecuta un programa. Contiene información en tiempo real sobre procesos y el estado del kernel.

**DIRECTORIO /ROOT**

Se trata del directorio /home del usuario root o administrador del sistema.

**DIRECTORIO /SBIN**

Su función es similar al directorio /bin, pero, a diferencia del /bin, en él se almacenan binarios/ejecutables que solo puede ejecutar el usuario root. 

**DIRECTORIO /SRV**

Lo usamos para almacenar directorios y datos que usan ciertos servidores que podamos tener instalados en nuestro ordenador. 

**DIRECTORIO /TMP**

Este directorio almacena los archivos temporales y las variables para que los programas puedan funcionar de forma adecuada, es de los directorios más importantes a la hora de comprometer maquinas. 

**DIRECTORIO /USR**

En este directorio encontramos la gran mayoría de programas instalados en nuestro SO. El contenido de este es accesible para todos los usuarios y es de solo lectura. 

**DIRECTORIO /VAR**

En este directorio encontramos los archivos de datos variables y temporales, por ejemplo, los registros del sistema (logs), los registros de programas que tenemos instalados en el SO, archivos spool, etc. 

La principal función de este directorio es detectar problemas y solucionarlos, se recomienda usar /var en una partición propia. 

**DIRECTORIO /SYS**

Contiene la información similar a la del /proc. Dentro de este directorio podemos encontrar información estructurada y jerárquica acerca del kernel de nuestro equipo, de nuestras particiones y sistemas de archivo, de drivers, etc. 

**DIRECTORIO /LOST-FOUND**

Se crea en las particiones de disco con un sistema de archivos ext después ejecutar herramientas para restaurar y recuperar el SO por ejemplo fsch.

Si nuestro sistema no ha presentad problemas, este directorio estará completamente vacío. En caso de que hayan habido problemas, este directorio contendrá ficheros y directorios que han sido recuperados tras la caída del SO. 

# **DIRECTORIOS MÁS RELEVANTES COMO PENTESTER**

### **/etc**

**¿Por qué importa?:**  

Contiene **archivos de configuración** del sistema y servicios. Aquí puedes encontrar:
 
-/etc/passwd – usuarios del sistema.
-/etc/shadow– hashes de contraseñas (requiere privilegios root).
      
Archivos como:

/etc/ssh/sshd_config → configuración del SSH.
/etc/sudoers → quién puede usar sudo.

- **Uso común como pentester:**

- Enumerar usuarios.
- Analizar servicios mal configurados.
- Intentar escalada de privilegios leyendo archivos sensibles si tienes acceso como usuario bajo.

### **/home**

- **¿Por qué importa?:**  
    Contiene los archivos personales de los usuarios.
    
- **Uso común como pentester:**
    
    - Robar archivos importantes o SSH keys (`~/.ssh/`).
    
    - Buscar credenciales en `.bash_history`, `.config`, `.git`, etc.

    - Revisar si hay scripts con contraseñas hardcodeadas.

    - Analizar qué usuarios existen y qué privilegios tienen.

### **/tmp**

- **¿Por qué importa?:**  
    Directorio **escribible por cualquier usuario**, usado para **almacenar archivos temporales**.
    
- **Uso común como pentester:**
    
    - Subir payloads.
    - Ejecutar scripts.
    - Pivotar o persistir en la máquina.
    - Inyectar enlaces simbólicos para ataques de tipo TOCTOU.
### **/var**

- **¿Por qué importa?:**  
    Contiene **logs del sistema** y de servicios (como Apache, MySQL, etc.).
    
- **Uso común como pentester:**
    
    - Leer `/var/log/auth.log`, `/var/log/apache2/access.log`, etc. para:
        - Encontrar contraseñas en texto plano.
        - Detectar actividad de usuarios.
        - Limpiar tus huellas si tienes privilegios.
    - Revisar correos locales (`/var/mail/usuario`).