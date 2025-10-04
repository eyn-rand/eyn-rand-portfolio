# **¿QUÉ SON?**

En bash la lectura de permisos es fundamental. Lo primero que hay que tener en cuenta es que los permisos de un archivo o directorio siempre se van a dividir primero en 3 grupos y además van a tener 3 permisos

ejemplo:

.rwxrw-r- eyn_rand eyn_rand <date> file.txt
drwxr--r-- eyn_rand eyn_rand <date> Prueba
El punto nos va a indicar que es un archivo... posteriormente vienen los permisos.
r=readable (se puede leer)
w=writable (se puede escribir)
x= executable (se puede ejecutar)

eyn_rand eyn_rand = hace referencia al usuario (propietario) y el grupo. EL primer "eyn_rand" se refiere al propietario y el segundo al grupo. 

# **CAMBIO DE PERMISOS CON: chmod** 

Chmod lo ejecutamos para modificar permisos... significa change mode.

cada archivo directorio tiene permisos para 3 tipos de usuarios..

u = user
g = group
o = others

r = read
w = write
x = execute

"+" = agregar permiso
"-" = quitar permisos
"=" = establecer solo ese permiso

ejemplos:

**chmod o+r archivo.txt** = le da permisos a otros de lectura

**chmod u=rw archivo.txt** = le da permiso al usuario únicamente de lectura y escritura

**chmod u-x, g-wx, o-wx** = esto le quitará permisos de ejecución al usuario, de escritura y ejecución a group y others. 

**chmod u+s ** = Esto va a dar permisos de super usuario al fichero indicado. Es decir 


# **NOTACIÓN OCTAL O NÚMERICA**

La notación octal o númerica es otra forma de dar permisos...

Como ya sabemos podemos otorgar permisos a los 3 diferentes grupos. 


|USERS     |GROUP     | OTHERS
| R - -        | - W -        |   - - X
|  1 0 0       |  0 1 0       |   0 0 1         ---> BINARIOS
-------------------------------
| 2 1 0        |  2 1 0        |   2 1 0

En Binarios todo se maneja en 0 y 1 por eso es binario... y empezamos elevando desde la potencia 0 utilizando una base 2. Vamos a empezar a elevar desde la derecha a la izquierda y únicamente se toman en cuenta las pocisiones con un valor positivo es decir 1. 

execute= 2⁰ = 1
write= 2¹ = 2
read= 2² = 4

Por lo tanto...

Execute = 1
Write = 2
Read = 4

por ejemplo un permiso: 755   


|USER   | GROUP    | OTHERS
| 7         |   5             |   5
| 4+2+1|   4+1         |    4+1
-------------------------------
|rwx       |  r-x            |    r-x


# **CAMBIO DE PERMISOS: chown**

chown lo ocupamos para cambiar propietarios y grupos.. como bien su nombre indica, change owner.

**Sintaxis del comando**

chown [flags] usurio:grupo archivo.txt
ejemplo:

chown test archivo.txt --> le cambiamos el propietario a archivo.txt

chown  test:test archivo.txt --> Le cambiamos el propietario y el grupo a archivo.txt


# **CAMBIO DE PERMISOS CON STICKY BIT: chmod +t**

Es un permiso especial que se aplica principalmente a directorios. Evita que los usuarios eliminen archivos de otros dentro de un directorio, incluso si tienen permiso de escritura sobre este. El sticky bit hace que únicamente el propietario de dicho archivo lo pueda eliminar o renombrar. 

sintaxis:

chmod +t nombre_de_carpeta/archivo

En Octal:

1000

por tanto chmod 1755 /carpeta = chmod +t /carpeta

# **ATRIBUTOS EXTENDIDOS**

Son banderas especiales que el sistema de archivos puede aplicar a archivos/directorios para cambiar su comportamiento. Cabe resaltar que estos atributos van más haya de los permisos convencionales, inclusive siendo root o teniendo permisos de escritura, al aplicar estos atributos se verá afectado el comportamiento

**Comandos:**

**lsattr** lo usamos para mostrar los atributos extendidos. La sintaxis es lsattr archivo.txt

**chattr** Lo usamos para cambiar los atributos extendidos. La sintaxis es chattr +/- [atributo] archivo.txt

ejemplo:
❯ lsattr file.txt
---------------------- file.txt
❯ sudo chattr +i file.txt
❯ lsattr file.txt
----i----------------- file.txt

Los atributos más utilizados son:

"+i" = inmutable, es decir no se puede borrar.

"+a" = append, Solo se le puede añadir contenido

"-i" = quitar inmutabilidad

"-a" = quitar append. 

# **PERMISOS ESPECIALES - SUID Y SGID**

Son permisos especiales que se pueden aplicar a archivos ejecutables, por ejemplo, python, nmap, systemmd, etc.. En el caso de SGID a directorios. 

Cuando un archivo tiene activo SUID cualquier usuario que ejecute dicho archivo lo hará con privilegios de root. 

ejemplo:

-rwsr-xr-x 1 root root 12345 Aug  2 12:30 /usr/bin/passwd

La s indica que tiene el bit SUID activo. 

se puede modificar esto con:

sudo chmod u+s <ejecutable> ---> también se puede ejcutar como root. 

para grupos g+s, u+

Para quitar utilizamos "-"

ejemplo:  chmod u+s /bin/bash ---> al ejecutar /bin/bash -p nos dará una shell como root. 

En octal:
SUID = 4000
SGID = 2000
SUID + SGID = 6000

por lo tanto si otorgamos permisos 4755 eso es equivalente a u+s
por tanto si otorgamos permisos 6755 = u+s, g+s.

# **CAPABILITIES**

Los capabilities viene de capacidad... y son una forma más "segura" de  dar privilegios sin la necesidad de otorgar permisos root por completo. En lugar de darle a un ejecutable todo el poder, únicamente se le otorgan los permisos que necesita. 

**Comandos:**

**getcap**: usamos getcap para ver las capabilities de un archivo. La sintaxis correcta es getcap /ruta/al/archivo

**setcap**: usamos setcap para proveer de esos capabilities. 

**setcap -r**: usamos setcap para quitar capabilities.

**SIntaxis**:

setcap [CAPABILITY] /ruta/del/archivo

tipos comunes de CAPS*

cap_net_bind_service ---> Permite abrir puertos
cap_net_raw -----> Enviar paquetes raw (como ping)
cap_sys_admin -----> Practicamente root




