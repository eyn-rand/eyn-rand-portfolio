
---
- Tags: #web #http #comunicación
- ---
##### QUÉ ES?

El Método GET o simplemente GET, se utiliza para soliciar información a un servidor. Cuando abrimos una página web o hacemos click en algún enlace, nuestro navegador envía una petición por GET al servidor de esa pagina. 

```bash

GET /index.html HTTP/1.1
Host: ejemplo.com
```

Esto básicamente le dice al [[Servidor]]: Mandame el archivo index.html

##### CÓMO SE ENVÍAN LOS DATOS?

Los datos que se envían al servidor van a ir introducidos en la URL justamente después del signo "?"

```bash
https://ejemplo.com/busqueda?query=linux&pagina=2
```

A esa URL se le llama **query string** o **cadena de consulta**.

**query=linux** (query es el parametro que indica lo que queremos buscar) En este caso todo lo relacionado a linux. 
**pagina=2** (pagina es otro parametro, 2 es el valor)Indicamos al servidor que queremos la segunda pagina de la busqueda. 

Cada paramentro se separa por **&**
El [[Servidor]] leé los parametro y devuelve la información.