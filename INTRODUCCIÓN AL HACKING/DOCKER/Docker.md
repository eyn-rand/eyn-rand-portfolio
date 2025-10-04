
---
- Tags: #Docker #redes 
----

### 1. Qué es? 

Docker es una tecnología que permite empaquetar una aplicación junto con todo lo que necesita para funcionar, es decir, todos los recursos necesarios. Todo esto se empaqueta dentro de algo que se llama "contenedor".
Un contenedor es ligero, porque casi no consume recursos, se ejecuta sobre el mismo Host, es decir, usa el kernel del host y además es muy rápido de creear y destruir. 

Docker es como una caja portátil que lleva una aplicación lista para funcionar desde cualquier parte. Es como tener varias apps aisladas c/u con su propio entorno. 

### 2. Cómo se instala? 

Docker se instala haciendo

**comando**

apt install docker.io

service docker start %% Esto para iniciar el servicio.%%

### 3. Creación y secciones de un DockerFile

**FROM**

- Indica de qué imagen base partes.

Ejemplo:

`FROM ubuntu:20.04`

Esto significa: “quiero crear mi imagen a partir de un Ubuntu 20.04”.

**RUN**

Ejecuta comandos dentro de la imagen durante la construcción.

Ejemplo:

`RUN apt-get update && apt-get install -y python3`

Aquí actualizamos repositorios e instalamos Python3 en la imagen.

**COPY**

- Copia archivos del host (tu máquina) al contenedor.

Ejemplo:

`COPY app.py /app/`

**CMD**

- Define el comando por defecto que se ejecuta cuando arrancas un contenedor basado en esa imagen.

Ejemplo:

`CMD ["python3", "/app/app.py"]`

Cada vez que levantes un contenedor de esta imagen, se ejecutará ese comando.

Creamos un Dockerfile con 

FROM ubuntu:latest

MAINTAINER Eyn_Rand "eyn.rand.attacks@gmail.com" %%Nos dice quien creo el contenedor".%%

Para la creación del contenedor lo tenemos que hacer con 

**docker build -t _nombre_ /ruta/** %%el nombre siempre debe de ir con minuscula para no romper lógica de doker%%

Esto nos está creando una imagen. La imagén es como una plantilla inmutable de solo lectura que contiene, un SO (Lígero, no como el de una VM) Librerías y recursos. Es como si la imagen fuera las instrucciones compiladas, junto a las herramientas necesarias y listas para ser armadas y funcionales.

El contenedor es la instancia donde la imagen va a correr y se va a ejecutar. 

Para visualizar la imagén que creamos utilizamos

**docker images**

Para ejecutar una imagen y crear un contenedor tenemos que ejecutar

**docker run**

además agregamos

**-d** = Deja corriendo Docker en segundo plano 
**-i** = Que sea interactivo
**-t** = Que disponga de una consola. 

agregamos un nombre al contenedor (ahora si puede haber mayusculas) e agregamos la imagen a abrir

**comando:
docker run -dit --name myContainer my_first_image**

Con **docker ps** podemos ver los contenedores que hemos creado. 

para entrar en el contenedor ocupamos ya que lo dejamos corriendo en segundo plano, hacemos:


**docker exec -it myContainer bash**

Básicamente indicamos que se ejecute dicho contenedor y que además sea interactivo y disponga de una consola, además agregamos que se nos abra con una bash. 

Al hacer eso entramos en el contenedor. Pero, hay que tener en cuenta que no hay nada y muchos comandos no vienen porque para eso hay que instalar los paquetes correspondientes, es un entorno con los minimos recursos para que funcione, cada persona tiene que dar instrucciones de lo que se quiere instalar por defecto para que corra el contenedor. Las instrucciones se irán agregando en las imagenes. 

Para parar/detener un contenedor ocupamos:

**docker stop docker_id***

%%El docker_id lo podemos ver con docker ps%%


##### Comandos 

**Manejo de Contenedores**

`docker run <imagen>                # Crea y ejecuta un contenedor`
`docker start <id/nombre>           # Arranca un contenedor detenido`
`docker stop <id/nombre>            # Detiene un contenedor en ejecución`
`docker restart <id/nombre>         # Reinicia un contenedor`
`docker exec -it <id/nombre> bash   # Entra al contenedor con bash`

**Borrar contenedores**

`docker rm <id/nombre>              # Borra un contenedor detenido`
`docker rm -f <id/nombre>           # Borra un contenedor en ejecución (forzado)`
`docker rm <id1> <id2> <id3>        # Borra varios contenedores a la vez`
`docker rm $(docker ps -aq)         # Borra TODOS los contenedores detenidos`
`docker rm -f $(docker ps -aq)      # Borra TODOS los contenedores (forzado)`
`docker container prune             # Limpia todos los contenedores detenidos`

**Manejo de imágenes**

`docker images                      # Lista imágenes descargadas`
`docker rmi <id/imagen>             # Borra una imagen`
`docker rmi <id1> <id2>             # Borra varias imágenes a la vez`
`docker rmi $(docker images -q)     # Borra TODAS las imágenes`
`docker image prune                 # Limpia imágenes sin usar`

### 1. Port forwarding (reenvío de puertos)

Sirve para que un servicio que está dentro de un contenedor sea accesible desde fuera (desde tu host o incluso desde internet).

**Sintaxis:**

`docker run -p <puerto_host>:<puerto_contenedor> <imagen>`

**Ejemplo**:

`docker run -p 80:8080 mi_imagen`

El puerto 80 del host (tu máquina) se conecta al puerto 8080 del contenedor.
Así, si entras en http://localhost:80, realmente estás llegando al puerto 8080 dentro del contenedor.

## **2. Monturas (volúmenes o mounts)**

Sirven para **compartir archivos/directorios entre el host y el contenedor**.  
Esto es esencial para **persistir datos** (porque si borras un contenedor, normalmente se pierde todo lo que había dentro).

**Sintaxis básica:**

`docker run -v <directorio_host>:<directorio_contenedor> <imagen>`

**Ejemplo:**

`docker run -v <directorio_host>:<directorio_contenedor> <imagen>`

El contenedor podrá leer y escribir en /datos, y esos cambios se verán reflejados en /home/usuario/datos del host.

Si quieres que el contenedor solo lea (sin escribir):

`docker run -v /home/usuario/datos:/datos:ro mi_imagen`


### Docker a partir de un archivo precreado

Cuando ya tenemos un archivo tipo docker y queremos crear la imagen y además ponerlo a correr tenemos que jugar con Docker compose, que básicamente son varios contenedores trabajando al mismo tiempo para que pueda funcionar una app. Cada uno en su entorno independiente.

para hacer eso ocupamos 

**docker-compose up -d**

### Descargar VULHUB

https://github.com/vulhub/vulhub

git clone https://github.com/vulhub/vulhub.git

docker-compose up -d %%Dentro de la vuln a aprovechar%%