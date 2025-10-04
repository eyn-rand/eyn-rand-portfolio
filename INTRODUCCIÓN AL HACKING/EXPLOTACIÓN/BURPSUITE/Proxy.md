
----
- Tags: #herramienta #Proxy #redes #Burpsuite #web 
- ----

**Qué no es y a la vez sí** 

Un proxy es un intermediario entre nuestra maquina e internet que maneja solicitudes en nuestro nombre, ocultando nuestra dirección IP para proteger privacidad y seguridad. Esos son los usos principales de los proxys, ocultar IP real o enrutar tráfico por otro servidor. 

**Burp Proxy**

Únicamente Intercepta, analiza y modifica tráfico web. No cambia la IP. 

###### Intercept

Es una funcionalidad dentro de Burp proxy.
Permite detener el tráfico HTTP/HTTPS. Mientras el tráfico está detenido podemos modificar o decidir si enviar o descartar las peticiones/respuestas. 

**IMPORTANTE!**
Muchas veces dentro del intercept, nos interesa ver la respuesta que se emite. Para eso vamos a tener que...

```bash
#Click derecho -> Do intercept -> Response to this request
```









