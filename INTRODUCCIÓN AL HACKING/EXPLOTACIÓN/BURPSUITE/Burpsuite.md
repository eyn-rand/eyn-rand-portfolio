
---
- Tags: #herramienta #explotación #web #redes #Burpsuite 
- ---
##### QUÉ ES?

Burpsuite es una herramienta de Hacking, su principal objetivo es analizar, manipular y explotar la comunicación entre un navegador y una aplicación web. 
Básicamente Burpsuite actúa como intemediario entre nuestro equipo y el servidor web. 

```bash
# Navegador intenta conectarse al servidor web
[Navegador] ---> GET /login HTTP/1.1 ---> [Burp Proxy Interceptor] ---> [Servidor Web]
                        ↑
                        │
                 (Burp intercepta la petición)
                 │
         [Opcional: modificar la petición]
                        │
                        ↓
[Navegador] <--- 200 OK <--- [Burp Proxy Interceptor] <--- [Servidor Web]
                        ↑
                        │
                (Burp intercepta la respuesta)
                        │
         [Opcional: modificar la respuesta]
```

1. Navegador envía una petición HTTP/HTTPS (por ejemplo, login o formulario).

2. Burp Proxy actúa como intermediario:

	Intercepta la petición antes de enviarla al servidor.

	Permite modificar headers, parámetros, cookies, etc.

3. La petición modificada (o sin modificar) llega al Servidor Web.

4. La respuesta del servidor pasa de vuelta por Burp, que puede:

5. Mostrarla tal cual.

6. Permitir modificaciones (por ejemplo, para probar XSS o manipular tokens).

7. Finalmente, la respuesta llega al Navegador.

##### MODOS DE OPERACIÓN

Burpsuite cuenta con diferentes modos de operar...

- **[[Proxy]]**
- **[[Intruder]]
- **[[Repeater]]



