

# **¿QUÉ ES UNA IP Y UN BYTE/ BIT?**

1 bit es la únidad más pequeña de la información y se constituye de 2 valores 1 y 0, 1 hace referencia a encendido y 0 apagado. 
Un byte es simplemente un grupo de 8 bits.  Cuando hablamos de bytes, podemos decir que es un grupo de 8 bits o sea, 2⁸ = 256.

1 byte

00000000 a 11111111 ---> Hay 256 combinaciones posibles.

En la práctica

Con un solo byte (8 bits) puedes representar:

- 256 caracteres distintos
- 256 colores
- 256 códigos de instrucciones
- Y mucho más, dependiendo del contexto

Estos bytes/bits no tienen significado hasta que los interpreta un formato, programa o protocolo. Por ejemplo: ASCII (archvios de texto), PNG,JPEG (Imagen), MP3,WAV (AUDIO), Protocolos de red, etc. 
# **DIRECCIÓN IPv4**

Las IP'S son identificadores númericos únicos que se utilizan para identificar dispositivos en una red. Pueden ser, de ordenadores, routers,servidores,y otros dispositivos.

Las direcciones IPv4 se utiliza en un formato de 32 bits, cuando hablamos de bits hablamos de 0's y 1's. Las IPv4 están compuestas de 32 bits. En este caso son 4 octetos de 8 bits. 

por ejemplo:

**comando:** echo "$(echo "obase=2; 192" | bc) 168.111.42"

192.168.111.42 = 11000000.168.111.42 ---> 8 bits

Ya que la IPv4 es de 32 bits. Únicamente podría haber 4294967296 IP'S (2^32). Sin embargo hay más humanos que el total de posibilidades de IPv4.

#  **DIRECCIÓN IPv6**

La dirección IPv6 es lo mismo que la IPv4 únicamente cambia que debido al problema que se enfrenta en IPv4 con respecto a la cantidad de combinaciones vs la cantidad de seres humanos... La IPv6 no tiene este problema ya que esta es de 128 bits (2^128). 

2^128=340282366920938463463374607431768211456

La IPv6 no se representa en octetos, sino en notación hexadecimal y se separa por " : " por ejemplo:

**2001:0db8:85a3:0000:0000:8a2e:0370:7334**


