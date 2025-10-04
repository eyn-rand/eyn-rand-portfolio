
---
- Tags : #protocolo #web #transferencia #puerto-80 #herramienta 
---

HTTP es el protocolo de comunicación que permite la transferencia de información en la web. Con HTTP podemos transferir texto,imagenes,videos e hipervínculos. 

El puerto por defecto es el 80. El problema con HTTP es que no cifra la información, lo que significa que los datos viajan en claro... es decir, un atacante podría interceptar la comunicación y podría ver todo. Por ejemplo, si alguien llega a hacer sniffing con WireShark, podría ver todo.

**HTTPS**

Es la versión segura de HTTP,
Usa SSL/TLS que son protocolos de seguridad que cifran la comunicación entre navegador y servidor web. El puerto por defecto es el 443. 

---

### Cómo sabemos si realmente SSL es seguro? 

 **OpenSSL** es una biblioteca súper usada para todo lo relacionado con cifrado y certificados.Por ejemplo, si yo quiero inspeccionar el certificado de una página ocupamos: 

```bash
openssl s_client -connect ejemplo.com:443
```

Esto abre una conexión con el servidor en el puerto 443 y nos muestra los detalles del certificado: 

- hasta cuándo es válido 
- quién lo emitió
- qué algoritmo de cifrado usa. 

Eso de entrada nos permite ver si un servidor tiene un certificado expirado o débil

----
##### SSLSCAN

**SSLScan** es más ligero, más directo: básicamente me dice “este servidor soporta tal protocolo, tal cifrado y tal certificado”. No es tan exhaustivo como **SSLyze**, pero es mucho más rápido cuando solo quieres un vistazo inicial. 

**Para Instalar**

```bash
sudo apt update
sudo apt install sslscan
```

**Escaneo simple**
Puerto 443 por defecto:
```bash
sslscan ejemplo.com
```

**Escanear un puerto especifico**

```bash
sslscan ejemplo.com:8080
```


---
### POR QUÉ ES IMPORTANTE?

Hay vulnerabilidades historicas, una de esas es la famosa heartbleed...Una vulnerabilidad en Openssl

Podemos practicar y entenderla: [heartbleed](https://github.com/vulhub/vulhub/tree/master/openssl/CVE-2014-0160) Para abrirla usamos [[Docker Compose]]

