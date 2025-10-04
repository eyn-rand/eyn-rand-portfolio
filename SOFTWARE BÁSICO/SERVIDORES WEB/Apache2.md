
---
- Tags: #software #server #web 
---

##### QUÉ ES?

Apache2 es un [[Servidor]] web. Es un programa que corre en un servidor y se encarga de Recibir las peticiones de los clientes. (Navegadores, curl, etc) y devolver páginas web o en general recursos (HTML,imágenes,json,etc)

Por defecto, Apache muestra los archivos desde /var/www/html

**EJEMPLO**

Cuando nosotros accedemos a http://ejemplo.com Nuestro navegador manda una petición por [[Método GET]]. 

```bash
GET /index.html HTTP/1.1
Host: miweb.com
```

Eso lo recibe apache2 y se encarga de proporcionar index.html a nuestra maquina.

##### CÓMO INSTALAR E INICIAR

```bash
sudo apt install apache2

sudo systemctl start apache2

sudo systemctl enable apache2  #inicia automaticamente al encender pc
```

