# **Qué es SSH?**

**SSH** significa **Secure Shell**.  
Es un **protocolo de red** que permite establecer una **conexión segura y cifrada** entre dos sistemas.

- Se usa principalmente para **administrar servidores de forma remota** (como entrar a una máquina Linux desde otra).
- Es el reemplazo moderno de **Telnet**, pero **mucho más seguro** (porque cifra toda la comunicación).
- Corre sobre el **puerto 22** por defecto (pero puede cambiarse por seguridad).

# **PARA QUE SE USA**

La secure shell tiene varios usos:

- Conectarse remotamente con otro equipo
- Copiar archivos entre equipos de forma segura (scp, sftp)
- Tunelizar puertos o tráfico (Port Forwarding)

# **PRÁCTICA**

Pra esta sección ocuparemos overthewire.org ---> empezamos desde el nivel 0

**LVL 0**

Nos tenemos que conectar medio ssh a bandit.labs.overthewire.org, en el puerto 2220 con el usuario bandit0 y la passw bandit0.

**comando:**
ssh bandit0@bandit.labs.overthewire.org -p 2220 

**LVL 0-1**

Tenemos que encontrar la contraseña **ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If** en el archivo readme. Y conectarnos medio SSH a bandit1 al mismo puerto. 


# **LECTURA DE ARCHIVOS ESPECIALES**


**LVL 1-2**

TEnemos que encontrar la siguiente contraseña en el archivo " - " para este tipo de arhivos necesitamos abrirlo de una forma distinta a **cat -** ya que si lo intenamos abrir de esa forma no resultará. Lo podemos abir con la ruta absoluta /home/bandit1/-, con cat ./- , o con 
cat $(pwd)/-... **263JGJPfgU6LtdEvgfWU1XP5yac29mFx**

![[Pasted image 20250807125908.png]]

**LVL 2-3**

AL igual que en el pasado tuvimos que encontrar la contraseña de un archivo que de titulo tenía espacios por lo que no se podía abir de manera regular,  se tuvo que abrir con /home/bandit2/--s*, /home/bandit2/* , cat $(pwd)/* 

**MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx**

------- 
# **BUSQUEDA PRECISA**



**LVL 3-4**

AL igual que en el pasado tuvimos que encontrar la contraseña de un archivo que estaba oculto, el nombre era confuso por lo que empleamos la ventaja de autocompletado de zsh anotar desde el primer punto a ver si se completaba. el comando fue 

**comando:**
find . -type f | grep "...Hiding....." | xargs cat

**2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ**


**LVL 4-5**

AL igual que en el pasado tuvimos que encontrar la contraseña de un archivo que estaba oculto y había muchos archivos y muchos tenían diferentes tipos de datos por lo que al aplicar cat -file0x salían muchos símbolos ilegibles. Porseguimos a analizar que tipo de archivos son, y posteriormente a leer el correcto. 

**comando:**

find . -type f | grep "\-file00" | xargs files

find . -type f | grep "\-file07" | xargs cat


4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw

**LVL5-6**

Buscamos en la carpeta y era un directorio con muchas subcarpetas y muchos archivos, había algunas pistas el dashboard del nivel e hicimos una busqueda avanzada con las especificacios,

find . -type f -readable ! -executable -size 1033c 

find . -type f -readable ! -executable -size 1033c | grep "-file002" | xargs file

find . -type f -readable ! -executable -size 1033c | grep "-file002" | xargs cat

**HWasnPhtq9AVKe0dmk45nxy20cvUa6EG**

**LVL 6-7**

Buscamos en la carpeta y era un directorio con muchas subcarpetas y muchos archivos, había algunas pistas el dashboard del nivel e hicimos una busqueda avanzada con las especificacios,

find / -type f -size 33c -user bandit7 -group bandit6

cat /var/lib/dpkg/info/bandit7.password

**morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj**

---
# **TIPOS DE FILTRADOS**
**LVL 7-8**

Buscamos había algunas pistas el dashboard del nivel e hicimos una busqueda avanzada con las especificaciones

**comando**: 

cat data.txt | grep "milllionth"

dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

**LVL 8-9**

En este nivel ocupamos sort ya que nos decía las pistas que la contraseña era una linea única que solo se repite una vez, por lo que ocupamos sort y uniq, sort para acomodar y uniq -u para únicamente selecciónar la que se repite úna vez. 

**comando:** sort data.txt | uniq -u 

**4CKMh1JI91bUIZZPXDqGanal4xvAg0JM**

**LVL 9-10**

En este nivel se nos dice que la contraseña se encuentra dentro de un archivo antecedido por mucho signos "=". Al leer el archivo hay muchos simbolos ilegibles por lo que con strings listamos únicamente los simbolos en linea de texto

**comando**: 

strings data.txt | grep "\==="

**FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey**

# **CODIFICACIÓN Y DECODIFICACIÓN

**LVL 10-11**

En este nivel se nos pide que los datos están codificados en base64 por lo que tenemos que decodificarlos. 
Por lo que ocupamos base64, ocupamos el codigo con -d (decode) para que nos lo decodifique. Podemos identificar el base64 ya que termina con \==

**comando:**
echo "VGhlIHBhc3N3b3JkIGlzIGR0UjE3M2ZaS2IwUlJzREZTR3NnMlJXbnBOVmozcVJyCg \==" | base64 -d

**dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr**

# **CIFRADO CESAR**

LVL 11-12

El cifrado cesar uno de los más antiguos de la historia, resulta que lleva el nombre del emperador julio cesar. Se basa en rotar la letra, recorriendo 13 posiciones:

ejemplo:
abcdefghijklm = nopqrstuvwxdyz

|Letra original|Letra cifrada (ROT13)|
|---|---|
|a|n|
|b|o|
|c|p|
|d|q|
|e|r|
|f|s|
|g|t|
|h|u|
|i|v|
|j|w|
|k|x|
|l|y|
|m|z|
|n|a|
|o|b|
|p|c|
|q|d|
|r|e|
|s|f|
|t|g|
|u|h|
|v|i|
|w|j|
|x|k|
|y|l|
|z|m|

comando cat data.txt | tr '[A-Za-z]  [N-ZM-A] 

**7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4**

# **CIFRADO HEX Y DESCOMPRESOR DE ARCHIVOS AUTOMÁTICO BASH 

LVL 12-13

Nos topamos con un archivo hexadecimal al conectarnos via SSH. 
Copiamos el Hexadecimal, que es un sistema de cifrado a nuestro equipo en un documento nuevo. 

![[Pasted image 20250809081227.png]]

**comando:**
cat data | xxd -ps | xargs

lo que hace este comando es eliminar los laterales del codigo hexadecimal, ya que lo de interes son las columnas del centro, no las de la izquierda ni derecha. Para eso ocupamos -ps. y por último xargs ya que además de tomar la salida, también la compacta en una sola linea. 

![[Pasted image 20250809081750.png]]

Como vimos que el resultado tenía espacios agregamos un comando más. 

**comando:**
tr -d " " ----> tr (transform) con la flag -d elimina cualquier caracter que se le indique en este caso " " el espacio. 


![[Pasted image 20250809082637.png]]

Proseguimos a aplicar una decodificación, es decir, mostrarnos lo encriptado con xxd -r al archivo donde guardamos el hex. aplicamos el **comando** **sponge** ya que varias cadenas modificando una salida causa errores y con sponge lo usamos con ese proposito almacenar modificaciones en un mismo destino.

**cat data | xxd -r | sponge data**

Una vez habiendo reemplazado el archivo con el reverse (-r), lo analizaremos con ghex... ya que al tratar de leerlo con cat fue imposible al ser un archivo cifrado  además al aplicar file data para ver el tipo de archivo marcaba que es un comprimido. 

![[Pasted image 20250809090927.png]]

**comando ghex data**

![[Pasted image 20250809084917.png]]

Como podemos ver la linea empieza con 1F 8B, eso corresponde a los magic numbers. Los **magic numbers** en hex son como la “huella digital” de un archivo:  
son unos **bytes iniciales específicos** que indican de qué tipo de archivo se trata

en este caso utilizamos wikipedia /list of signatures

Las 20 firmas más usadas.

| Formato             | Magic number (hex)                                | ASCII / Observaciones |
| ------------------- | ------------------------------------------------- | --------------------- |
| **PNG**             | `89 50 4E 47 0D 0A 1A 0A`                         | ‰PNG....              |
| **JPEG/JPG**        | `FF D8 FF`                                        | —                     |
| **GIF87a**          | `47 49 46 38 37 61`                               | GIF87a                |
| **GIF89a**          | `47 49 46 38 39 61`                               | GIF89a                |
| **PDF**             | `25 50 44 46`                                     | %PDF                  |
| **ZIP**             | `50 4B 03 04`                                     | PK..                  |
| **RAR**             | `52 61 72 21 1A 07 00`                            | Rar!...               |
| **7-Zip**           | `37 7A BC AF 27 1C`                               | 7z..'.                |
| **GZIP**            | `1F 8B`                                           | —                     |
| **ELF (Linux)**     | `7F 45 4C 46`                                     | .ELF                  |
| **EXE/DOS MZ**      | `4D 5A`                                           | MZ                    |
| **ISO**             | `43 44 30 30 31` (en offset 0x8001)               | CD001                 |
| **BMP**             | `42 4D`                                           | BM                    |
| **TIFF (Intel)**    | `49 49 2A 00`                                     | II*.                  |
| **TIFF (Motorola)** | `4D 4D 00 2A`                                     | MM.*                  |
| **MP3 (ID3)**       | `49 44 33`                                        | ID3                   |
| **WAV**             | `52 49 46 46` (seguido de `57 41 56 45`)          | RIFF....WAVE          |
| **MOV/QuickTime**   | `00 00 00 14 66 74 79 70`                         | ....ftyp              |
| **MP4**             | `00 00 00 18 66 74 79 70`                         | ....ftyp              |
| **SQLite DB**       | `53 51 4C 69 74 65 20 66 6F 72 6D 61 74 20 33 00` | SQLite format 3       |
En este caso vamos a utilizar 7z para descomprimir ya que podemos ver lo que vamos a descomprimir con l y vamos a descomprimir prácticamente cualquier tipo de archivo con x, por tanto... (renombramos data a data.gz)

**comando:**
7zip  l data.gz

![[Pasted image 20250809091031.png]]

ahora, lo descomprimimos con 7z x data.gz y leemos data2.bin, igual fue imposible leer, y al aplicar file igual era un comprimido.

![[Pasted image 20250809091228.png]]

Hicimos lo mismo y nos encontramos con otro comprimido, como lo indican las instrucciones, era un archivo compreso multiples veces. 

# **SCRIPT** 

Diseñamos un escript para automatizar esta tarea, 


#!/bin/bash

 ``# ctrl + c``    -----> Creamos la función ctrl + c para interrumpir el script con ctrl c 
function ctrl_c() {  
	echo -e "\n\n[!]Saliendo...]"
	exit 1
}   ----> %% así se declaran funciones function [nombre de función] () {
función 
}%%

trap ctrl_c INT      ---- > %% indicamos que se capture la señal INT (interrumpir, lo que hace ctrl + c)  y en lugar de simplemente terminar active la función ctrl_c. %%

\# DECOMPRESOR

file_name='data.gz'  ------> %% Definimos la primer variable (en este caso el archivo a  descomprimir).%%

decomp_file_name="$(7z l $file_name | tail -n 3 | head -n 1 | awk 'NF{print $NF}')" --> %% 2da variable en este caso el archvio dentro de data.gz (tail, head, awk se refieren a números de lineas.) %%
7z x "$file_name"  &>/dev/null --> %%descomprime el file name y utilizamos stderr como stdout (&) para rediriglos al /dev/null y que no aparezca nada en consola. %%

while [ $decomp_file_name ]; do
	echo -e "\n[+]Descomprimiendo archivo : $decomp_file_name"
	7z x "$decomp_file_name" &>/dev/null"
	decomp_file_name="$(7z l $decomp_file_name 2>/dev/null | tail -n 3 | head -n 1 | awk 'NF{print $NF}')"
done  --> %%Ocupamos el bucle while indicando que mientras decomp_file_name tenga algo ( [ -n algo ]) se aplicara el bucle, como ahora $decomp_file_name era el archivo dentro de $file_name, tenemos que descomprimir ahora ese archvio $decomp_file, y al mismo tiempo hacer que ahora, el archivo original $decomp_file se vuelva el nuevo archivo descomprimido. %%

# **CLAVES Y CONEXIONES SSH**

lvl 13-14

**QUÉ SON?**

Los pares de claves SSH son dos claves criptográficamente seguras que pueden usarse para autenticar a un cliente a un servidor SSH. Cada par de claves está compuesto por una **clave pública** y una **clave privada**.

El **cliente** mantiene la **clave privada** y debe mantenerla en absoluto secreto. Poner en riesgo la clave privada puede permitir a un atacante no autorizado iniciar sesión en los servidores que están configurados con la clave pública asociada sin autenticación adicional. Como medida de precaución adicional, es recomendable cifrar la clave en el disco con una frase de contraseña.

La **clave pública** asociada puede compartirse libremente sin ninguna consecuencia negativa. La clave pública puede usarse para cifrar mensajes que **sólo la clave privada puede descifrar**. Esta propiedad se emplea como forma de autenticación

**comando:** 

ssh-keygen -t rsa -b 4096 

%%ssh-keygen: se usa para crear clave ssh.
	-t rsa : Tipo de clave a generar en este caso RSA
	-b 4096: Tamaño de clave en bits (mientras más garnde más segura, 4096 es muy fuerte.)%%


| Archivo    | Clave         | Se comparte?          | Función                                                                         |
| ---------- | ------------- | --------------------- | ------------------------------------------------------------------------------- |
| id_rsa     | Clave privada | **Nunca** se comparte | Es tu identidad secreta, sirve para demostrar que eres el dueño legítimo.       |
| id_rsa.pub | Clave pública | Sí se puede compartir | Se coloca en el servidor remoto para que este pueda verificar tu clave privada. |
[ CLIENTE ]                                    [ SERVIDOR ]
 id_rsa (privada)                              id_rsa.pub en ~/.ssh/authorized_keys
     │                                                                  │
     │ 1. Solicita conexión SSH                         │
     ├─────────────────────────>│
     │                                                                  │
     │ 2. Servidor crea un desafío cifrado        │
     │    usando la clave pública                        │
     │<───────────────────────── ┤
     │                                                                   │
     │ 3. Cliente descifra el desafío                    |
     con su clave  privada y envía la respuesta │
     ├─────────────────────────-->│
     │                                                                      │
     │ 4. Servidor verifica la respuesta usando la │
     │    clave pública que tiene registrada             │
     │                                                                          │
     │ 5. Si coincide → ACCESO SIN CONTRASEÑA ✅        

La clave privada es nuestra llave maestra, nunca se debe compartir.
La clave publica es el candado que va a estar en el servidor al que nos querramos conectar para que lo pueda abrir nuestra clave privada. 

La contraseña para el siguiente nivel está almacenada en:

**-/etc/bandit_pass/bandit14**

y **solo puede ser leída por el usuario `bandit14`**. En este nivel **no recibimos directamente la contraseña**, pero se nos proporciona **una clave privada SSH** que nos permite iniciar sesión como `bandit14`.
**NOTA: `localhost` es un nombre de host que hace referencia a la misma máquina en la que estamos trabajando.**

- Nos conectamos al servidor con el usuario **bandit13** usando SSH.
    
- Dentro del sistema, encontramos un archivo que parecía ser una clave privada **id_rsa**.
    
- Como solo el usuario **bandit14** podía leer la contraseña, usamos la clave privada para iniciar sesión como él:

	**comando**:
	ssh -i ssh.keyphrase bandit14@localhost

-i : lo ocupamos para indicarle a ssh que use una clave privada en especifico. -i viene de Identity file. 

localhost -> apunta a la propia maquina en la que estamos trabajando, es decir, aunque ya estamos dentro de la maquina bandit13, el servidor ssh nos permite conectarnos a nosotros mismos con otro usuario, es como abrir otra puerta ssh sin salir de la maquina. 

**MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS**



# **USO DE NETCAT**

##### **Qué es??**

**Netcat** es una herramienta de línea de comandos que sirve para escribir y leer datos en la red. Para la transmisión de datos, Netcat usa los protocolos de red TCP/IP y UDP.
Gracias a su universalidad, a Netcat se la llama “la navaja suiza del TCP/IP”. 

Como pentesters nos servirá para abrir conexiones, enviar y recibir datos, escuchar puertos, hacer túneles y mucho más. 

##### **Conexiones cifradas**
Cuando nos conectamos a un servidor sin cifrado con nc o un navegadorr http normal. Los datos que se envían viajan en texto plano, es decir cualquiera que intercepte el tráfico podrá leer todo. 

Para evitar esto, se usa SSL (Secure sockets layer) y TLS (Transport Layer Security) son protocolos que cifran la comunicación entre un cliente y un servidor. TLS es la versión que reemplazo a SSL. 

Funciona con el protocolo TCP lo único es que una vez establecido el 3WHS, ambos dispositivos establecen las claves de cifrado a usar durante la sesión. Posteriormente todos los datos se cifraran para que solo el cliente y el servidor puedan leerlos, pero, en el tráfico sean cifrados. 

##### **LVL 14-15**

 **Contexto**

En este reto, tenemos:

- **La contraseña actual** guardada en el archivo `/etc/bandit_pass/bandit14`.
    
- Un **servidor escuchando** en el puerto **30000** de `localhost`.
    
- El servidor espera recibir nuestra contraseña actual y, si es correcta, nos dará la contraseña del siguiente nivel (**Bandit 15**).

Únicamente tenemos que conectarnos al puerto 30000 en localhost(en la propia maquina). Para conectarnos a un puerto desde la propia maquina empleamos...

**comando:** 

nc localhost 30000

8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

##### **LVL 15-16

**Contexto del reto**

- La contraseña para pasar al siguiente nivel se obtiene enviando la contraseña actual a un servicio que escucha en **localhost, puerto 30001**.
    
- Este servicio **requiere que la conexión use SSL/TLS**, es decir, una conexión cifrada.
    
- Si envías la contraseña de forma “plana” (sin cifrar), el servidor no responderá correctamente o mostrará mensajes como “DONE”, “RENEGOTIATING” o “KEYUPDATE”.

Para lograr una conexión cifrada tenemos que hacerlo de la siguiente manera:

**Comando**: 

ncat --ssl localhost 30001

kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx

# **CREACIÓN ESCANERES BASH**

LVL 16-17

## Objetivo del reto

- Debes enviar la contraseña actual (nivel 16) a uno de los puertos **locales** en el rango **31000-32000**.
    
- Solo uno de esos puertos te devolverá la contraseña del siguiente nivel.
    
- Los demás puertos escuchan y te hacen eco (te devuelven lo que envías), sin darte la contraseña.
    
- Algunos puertos usan **SSL/TLS** (conexiones cifradas), otros no.

Básicamente tenemos que descubrir que puerto entre el 31000 y el 32000 es el correcto. Para eso emplearemos un poco de bash scripting para automatizar algunas tareas. 

Como lo vimos anteriormente vamos a empezar con la función ctrl + c

``#!/bin/bash

\#ctrl + c
function ctrl_c(){
	echo -e "\n\n[+]Saliendo...\n"
	exit 1
}
trap ctrl_c INT

\#Escaner

for port in $(seq 1 6535); do %% empezamos un bucle (seq 1-6535) y cada iteración se guardara en la variable $port%%

%%#Para la siguiente parte del scanner vamos a ocupar codigos de estado, 0 es exitoso y 1 es erroneo. Primero tenemo una forma de identificar los puertos abiertos.

ss -nltp

para ver si están abiertos o cerrados, podemos emplear: 

echo '' > /dev/tcp/127.0.0.1/22 

/dev/tcp es una característica especial de bash llamada redireccionamiento tcp, permite que bash abra una conexión tcp directamente desde una redirección de archivo.  Al lanzar un echo ' ' sin cadena, estamos indicandole a la maquina que entable una conexión a /dev/tcp mandandole una string vacía... si la conexión es exitosa, nos va a arrojar un codigo exitoso (0) sino un error (1)

echo $?

Habiendo confirmando la existencia de una conexión, podemos jugar con \&& y || para arrojar estados diferentes dependiendo el estado del comando

echo ' '> /dev/tcp/127.0.0.1/22 && echo -e "\n[+] El puerto está abierto" || echo -e "\n[+] El puerto está cerrado"

podemos encasillar (echo ' ' ....) y 2>/dev/null para que no muestre los errores.%%

El script al final quedaría:

Nos dirijimos al directorio /tmp de la maquina victima y ejecutamos:

mktemp -d %% Esto nos crea un directorio de trabajo en /tmp%% 

Dentro creamos un archivo sh, le damos permisos de ejecución y creamos el script.

**script**

#!/bin/bash


\#CTRL + C 

function (){
	echo "\n[+]Saliendo..."
	exit 1

}

	trap ctrl_c INT

\# Scanner

for port in $(seq 31000 32000); do
	(echo ' ' > /dev/tcp/127.0.0.1/$port) 2>/dev/null && echo "[+] $port - OPEN"
done

Obtuvimos un id_rsa y lo copiamos, le damos los permisos necesarios y accedemos con ssh -i, especificando el puerto y desde localhost. 


# **DIFERENCIAS Y EJECUCIÓN DE COMANDOS VIA SSH**

##### **LVL 17-18**

Básicamente en este nivel es un comparación de archivos:
Tenemos **dos archivos** con contraseñas:

- `passwords.old` → el archivo viejo.
    
- `passwords.new` → el archivo nuevo.
    

En el nuevo archivo **solo se cambió una línea**, y en esa línea está **la contraseña del siguiente nivel**.

**comando:** 

diff passwords.new passwords.old

\< = indica que se quitó
\> = indica que se insertó

x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO

##### **LVL 18-19**

Normalmente, cuando iniciamos sesión por SSH en un servidor, se ejecuta un archivo llamado **`~/.bashrc`**. La clave está en el archivo readme. En SSH podemos **enviar un comando directamente** para que se ejecute en el servidor y la conexión se cierre sin entrar al bash normal. Es decir, antes de que se ejecute .bashrc. 

ssh dirección@aconectar cat, ls, whoami,etc..

cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8

# **ABUSOS DE SUID PARA MIGRAR USUARIO Y CONEXIONES CON NCAT**

##### LVL 19-20

**Contexto**

Estás en bandit19.

Hay un binario en el home llamado bandit20-do.

Es un setuid binary: eso significa que, aunque tú lo ejecutes siendo bandit19, el proceso se ejecutará con los permisos de bandit20.

Esto te permite hacer cosas que normalmente no podrías, como leer /etc/bandit_pass/bandit20.

Ejecutamos el binario para ver su uso..

ejecutamos el binario con la ruta donde posiblemente está la contraseña. y por último accedemos a la carpeta especifica. 

0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO

##### **LVL 20-21**

Contexto

Estás en la cuenta bandit20.
Hay un binario suconnect (o similar) en tu home con setuid a bandit21. Este binario se conecta a un puerto que le indiquemos. Si es correcta la contraseña, nos devuelve la contraseña del siguiente nivel. 

**Solución**

Ya que se conecta a localhost tenemos que hacerlo desde la maquina bandit. **NOTA: Del puerto 0-1023 podríamos decir que son puertos privilegiados, por lo que solamente root puede modificarlos, del puerto 1024 -> cualquier usuario puede**

**comando:**

nc -nlvp 443


EeoULMCra2q0dSkYj561DX7s1CpBuOBt


# **TAREAS CRON**

##### **LVL 21-22

**¿Qué es un cron job?**

Un cron job es básicamente una tarea programada en Linux/Unix que se ejecuta automáticamente en el momento y frecuencia que tú le indiques.

Es como ponerle una alarma a un comando o script para que se ejecute solo, sin que tengas que estar presente.


**¿Dónde se definen?**

Existen varios lugares:

crontab personal de cada usuario (con crontab -e).

Archivos en /etc/cron.d/ → usados por el sistema o programas para definir tareas de forma centralizada.

Directorios especiales como /etc/cron.daily/, /etc/cron.hourly/, etc., que ejecutan scripts a intervalos fijos.

**Solución:**

EN la ruta especificada encontramos:

 \* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null

| Campo         | Valor `*`             | posición | FORMATO |
| ------------- | --------------------- | -------- | ------- |
| Minuto        | * = todos los minutos | 1era     | 00      |
| Hora          | * = todas las horas   | 2da      | 24HRS   |
| Día del mes   | * = todos los días    | 3era     | 1-31    |
| Mes           | * = todos los meses   | 4ta      | 1-12    |
| Día de semana | * = todos los días    | 5ta      | 0-6     |
tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q


##### **LVL 22-23

Es muy similar al ejercicio anterior, lo único que cambia es que ahora, tenemos que hashear una linea de texto

**Solución**

Una vez investigado las rutas cron y tmp, tenemos que calcular el hash. 

**comando:**

md5sum

Una vez hasheando el contenido podemos acceder a la ruta especificada en el script, ya que en /tmp es necesario conocer la ruta exacta, no podemos listar el contenido.  


**0Zf11ioIjMVN551jX3CmStKLYqjk54Ga**

##### **LVL 23-24

Es muy similar a los anteriores, ahora lo importante y lo que cambia es el script y la localización... 
Hay un programa que se ejecuta automaticamente mediante cron. 
El script encontrado recorre todos los archivos encontrados en el directorio, incluidos los ocutlos, posteriormente ignora los " . " y " .. ",  Revisa el propietario del archivo y si coincide con bandit23 ejecuta el script con un timeout de 60 seg y sino lo mata (signal = -s,  sigkill = 9)

**Solución:**

Básicamente tenemos que desarrollar un pequeño script que va a ejecutar bandit24 en /var/spool/bandit24/foo, hay que checar permisos ya que no podemos listar pero, si crear y ejecutar perms -wx (gracias al cron que encontramos). Lo que queremos encontrar es la contraseña que como ya sabemos se encuentra en /etc/bandit_pass/bandit24. 

nos vamos a tmp y creamos un directorio tmp para poder trabajar.

**comando:**
mktemp -d

dir_name=$(mktemp-d )

cd $dir_name

------------
dentro vamos a crear el script. Lo creamos y le otorgamos permisos de ejecución

ya que bandit24 es el único que puede leer su pass necesitamos que bandit24 muestre la passwrd de /etc/bandit_pass/bandit24 y nos la traiga a nuestro directorio en forma de archivo... ya que el script se va a ejecutar como bandit24 gracias al cron... 

#!/bin/bash

cat /etc/bandit_pass/bandit24 > /tmp/23742374/password.log
chmod o+r /tmp/23742374/password.log  %%para que todos puedan leer el archivo en caso de que nos arrastre los permisos de solo lectura por bandit24%%

--------
por último le damos permisos de ejecución y escritura para otros y lo copiamos a /var/spool/bandit24/script

chmod o+wx /tmp/23742374/password.log %%ya que bandit24 va a tratar de escribir y atravesar a este directorio por el script, necesitamos darle permisos de escritura y ejecución%%
cp script.sh /var/spool/bandit24/foo/script
y con watch -n 1 ls -l monitorizamos lo que pasa en el directorio cada segundo. 


gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8

# **BRUTE FORCING**

**LVL 24-25

**CONTEXTO**

Hay un daemon escuchando en el puerto 30002.

Para obtener la contraseña de bandit25, necesitas:

La contraseña de bandit24 (ya la tienes).

Un PIN numérico de 4 dígitos (0000 → 9999).


**Solución**

empleamos un bucle que itere desde el 0000 - 9999

en /tmp creamos un directorio y hacemos:

for pin in {0000..9999};do echo "gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8 $pin";done > combinations.txt

cat combinations.txt | nc localhost 30002 | grep -vE "Wrong|Please enter"

iCi86ttT4KSNe1armKiwbQNmB3YJP3q4

# **ESCAPANDO CON MORE Y VISUAL**

##### **LVL 25-26**

Contexto, pasar de nivel 25-26 es muy fácil, se hace con un ssh private pass. Sin embargo, al tratar de pasar encontramos que bandit26 no usa una /bin/bash sino un wrapper (/usr/bin/showtext) muestra un texto y nos vota. 

**SOLUCIÓN**

Forzar paginación para abrir vi y desde ahí lanzar una shell real. 

Lo primero a hacer es divir la terminal y hacer resize a donde estemos en bandit para que se vea forzado a usar paginanción. De tal forma que nos aparezca (--more--). Una vez viendo eso, ejecutamos " V " seguido de :set shell=/bin/bash, entramos en modo visual y en vi como sabemos, podemos ejecutar comandos, por lo que a una variable llamada shell le damos el valor de /bin/bash.

Presionamos "esc" y :shell.... ESto nos dara una shell como bandit26. 

##### **LVL 26-27**

Una vez en bandit26 vemos que hay un script que ejecuta comando como bandit27. revisamos en /etc/bandit_pass/bandit27 y encontramos la constraseña. 

upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB

# **GITHUB Y GIT CLONE**


##### **¿Qué es?**
Git es como un “historial” para tus archivos:
- Guarda cada cambio que haces en tu proyecto.

- Te permite volver a versiones anteriores si algo sale mal.

- Te ayuda a trabajar en equipo sin que se pierdan los cambios de nadie.

En pocas palabras: Git recuerda todo lo que haces en tu proyecto y te deja deshacer o revisar cambios cuando quieras.
##### **LVL 27-28**

Es bastante sencillo, necesitamos clonar un repositorio de un ssh donde encontraremos la passwd del siguiente nivel. 
**comando**:

git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo %%hay que especificar el puerto%%
Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN


##### **LVL 28-29**

Tenemos que de igual forma clonarnos un repositorio, sin embargo, en esta situación el archivo read.me fue modificado de manera que la constrañea no se ve. Para poder ver que cambios se le han hecho al repositorio tenemos que usar git log y git show. 

**SOLUCIÓN**

Entramos en el repo que queremos analizar.... 

git log

%%este comando sirve para ver el historial de commits, es decir cambios. Además nos da un ID de commit, un hash único que identifica cada cambio%%. 

git show IDCOMMIT

%%Nos sirve para ver los detalles de un commit especifico%%

4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7

##### **LVL 29-30**

En este nivel se nos pidió clonar un respositorio, para encontrar la contraseña tenemo que usar git branch ya que en el README.md se especificó que las contraseñas no se mostraban en el desarrollo principal. 

**solución:**

git branch -a %% Nos muestra todas las ramas disponibles%%

git checkout nombre_de_rama %%Lo usamos para acceder a la rama%%


qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL

##### **LVL 30-31**

Muy similar a lo anterior. 

##### **QUÉ ES UN TAG**

Un tag es una marca que se le pone a un punto espefico de un proyecto github en su historia. Normalmente se usa para marcar versiones importantes. ej. v1.0, v2.0. Es como un marcador para un commit para encontrarlo rápido después.

**Solución**

git tag

git show [tag]

fb5S2xb7bRyFmAvQYQGEqsbhVyJqhnDy

##### **LVL 31-32**

Similar a lo anterior, solo que aquí nos pide que agreguemos un commit al repositorio. 

**solución**

para agregar algo a un commit ocumapos git add -f, git commit -m, git push -u origin

git add -f key.txt%%añadir archivos que se quieran subir%%
git commit -m "Añadimos archivo" %%Guardar cambios y etiquetarlos%%
git push -u origin master%%Sube los commits al repo remoto%%

3O9RfhqyAlVBEZpVb6LYStshZoqoSx5K 