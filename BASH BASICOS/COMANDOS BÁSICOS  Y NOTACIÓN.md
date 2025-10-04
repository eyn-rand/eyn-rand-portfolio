# **COMANDOS BÁSICOS**

**which** : Which básicamente nos va a servir para determinar si está instalado algún binario... Nos aparecerá la ruta de donde se encuentra y eso determina que existe.

**alternativa:**

En algunos casos, cuando lleguemos a vulnerar alguna maquina donde no podamos ejecutar **which** podemos ejecutar:

**command -v**

**groups**: Mostrar grupos a los que pertenece el usuario actual

**ls -l**: como ya sabemos ls lo ocupamos para listar el contenido de un directorio... al agregar -l podemos ver lo que son, permisos, dueño, grupo, tamaño.

**ls -a:** Al agregar la flag -a ls nos listaria incluso los archivos ocultos, generalmente los archivos ocultos empiezan con ".", por ejemplo: /.ssh

**ls -la:** A diferencia de ls -l, ls -la nos va a mostrar lo mismo que ls -l sin embargo, al agregar -a (ls -la) nos mostraría incluso los archivos ocultos.

**sudo:** El comando sudo nos da permisos de super usuario (siempre y cuando nuestro usuario pertenezca a sudoers o al grupo sudo), posteriormente nos pedirá la contraseña y nos convertiremos en root

**su:** El comando su se refiere a switch user, usado por si solo nos llevará a cambiar de usuario a ROOT. 

**sudo -u**: La bandera -u indica la ejecución de un comando como otro usuario, es decir... sudo -u usuario comando. Esto ejecutará el comando como el otro usuario.

**useradd**: Lo ocupamos para crear usuarios además podemos asignarle una shell con -s y un directorio personal con -d o simplemente con -m

por ejemplo:

useradd pepe -s /bin/bash -d /home/pepe

**sudo passwd usuario** : Ocupamos este comando para poder cambiar contraseña a un usuario (lo tiene que hacer root o un usuario con permisos sudo)

**userdel usuario**: Ocupamos este comando para eliminar un usuarios, se tiene que ejecutar como root o con permisos sudo. Utilizando únicamente ese comando no se elimina el directorio principal /home/test... para elmiminarlo tendrríamos que usar la flag -r

**groupadd** : Lo ocupamos para crear grupos (siempre se tiene que usar con sudo/root ). 

**usermod** : Es importante agregar la flag -aG... -a = append, va a añadir a un usuario al grupo, independientemente si pertenece a otro. -G indica el grupo suplementario, no incial. Si queremos cambiar el grupo pirncipal únicamente usamos -g . Primero va el grupo al que queremos añadir y luego el usuario a añadir

**getent group nombre_de_grupo**: usamos este comando para verificar que usuarios pertenecen a determinado grupo. Esto con el fin de ver que usuarios pertenecen al grupo para poder eliminar el grupo.

**groupdel** : Para eliminar un grupo, primero tenemos que asegurarnos que los usuarios dentro de ese grupo, ya pertenezcan a otro, es decir, el grupo a eliminar no puede ser su grupo principal. 

**mkdir**: Crear un directorio. (Make directory)

**comando**: mkdir -p (Crear directorio + carpetas dentro)

ejemplo:

mkdir -p Directorio/{subdirectorio1,subdirectorio2}

**cp**: Copy, utilizamos este comando para copiar archivos. La sintaxis es, cp archivo.txt/carpeta/ /ruta/a/copiar. Para copiar, podemos hacerlo desde el directorio del archivo o poniendo la ruta del archivo. 

**mv**: Vamos a utilizar este comando para mover archivos o directorios de un destino a otro, muy similar a cp. Igual mv nos servirá para renmobrar un archivo. 

**cd** : De change directory, se usa para cambiar entre directorios. Cuando queremos retroceder de directorio usamos: "..", para volver al directorio raiz únicamente usamos "cd". De lo contraro usamos la ruta, por ejemplo: cd /home/eyn_rand/

**rm**: Lo usamos para eliminar directorios. Se emplea el uso de
-r cuando el directorio contiene ficheros o subcarpetas dentro. 
ejemplo:
rm -r Directorio

**ps**: Ocupamos este comando para verificar los procesos de un usuario, si queremos ver los procesos de un usuario en especifico empleamos la flag -u. 

**pkill**: Ocupamos para matar los procesos que coincidan con un nombre, sin importar quien los ejecute. Si quieremos matar todos los procesos de un usuario ocupamos -u. 

**xargs**: Es un comando que lee la entrada desde stdin y las convierte en argumentos de cualquier comando. Lo usamos concatenandolo a otros comandos por ejemplo:

find . -name file.txt | xargs rm

**awk**: Sirve para analizar y procesar patrones en archivos o en salida de otros comandos, permite filtrar,formatear y manipular texto linea por linea.

awk '/error/ {print $1, $2}' log.txt

%%Esto busca líneas que contengan "error" en `log.txt` y muestra solo la primera y segunda columna.%%

**tar**: Ocupamos tar para empaquetar y desempaquetar archivos. Es decir juntar varios archivos en uno solo, pero no los comprime. 

	tar -c archivo.tar carpeta/ ---- crear
	tar -x archivo.tar ------ extraer

**uname -m** : Verifica la arquitectura de una maquina, es util cuando un binario compilado es diferente. Si la maquina es x86_64 es 64 bits, si da i686 o i 386 es 32 bits, si da arm o aarch64 es ARM


##### **Agregar path a ~/.zshrc**

Si tenemos scripts en alguna ruta especifica y queremos que se agreguen al path, podemos agregar en el directorio zshrc...

**comando**:

export PATH="$PATH:\$HOME/ruta/scripts"
source ~/.zshrc %%recargar zsh%%

# **NOTACIÓN Y SIMBOLOS**
Estos símbolos nos sirven para ejecutar varios comandos, pero, siempre van a depender del resultado anterior. 

**;** = Ejecuta ambos comandos, independientemente si el primer comando falla o no, se podría leer como "y luego..."

\&& = Solo ejecutará el segundo comando si el primero tiene éxito es decir estado 0 , lo podriamos leer como "Y si funciona..." 

||= Solo ejecutará el siguiente comando, si el primero falla o tiene estado 0, tal cual se puede leer como " Solo si el primero falla"

| = Toma la salida de un comando y se la pasa como entrada al siguiente comando, se usa para encadenar comandos que trabajan con texto. 

111

# **CONDICIONES**

Los corchetes son una forma de hacer condiciones, equivalen a decir... "Si esto es verdadero haz esto" NOTA: SIEMPRE SE DEBE HACER ESPACIO ENTRE CORCHETES Y LA CONDICIÓN

**-f** = Básicamente pregunta, ¿Es un archivo regular y existe?
**-r** = Básicamente pregunta, ¿ Tengo permisos de lectura?

[ -f documento.txt ] && cat documento.txt

[ -r documento.txt ] && echo "Tengo permisos de lectura"
 


