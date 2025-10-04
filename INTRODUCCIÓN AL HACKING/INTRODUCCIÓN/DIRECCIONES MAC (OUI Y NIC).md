# ** QUÉ ES?**

La **dirección MAC** (Media Access Control) es un **identificador único** asignado a una **interfaz de red** (como el adaptador Wi-Fi o Ethernet) de un dispositivo. Está grabada físicamente en el hardware por el fabricante.

Es un número hexadecimal de 12 dígitos ( número binario de 6 bytes), y los diferentes fragmentos se dividen con " : ". 
Los primeros 6 digitos digamos:
**00:40:96** 
Identifican al fabricante llamado OUI (Organizational Uniue Identifier). La IEEE es la autoridad que asigna estos prefijos a los proveedores registrados.

Los últimos 6 digitos representan el controlador de interfaz de red (NIC), que es asignado por el fabricante. 

Hay una herramienta utilizada para trabajar con direcciónes MAC

**comando**: macchanger

Es una herramienta de Linux para la visualización y manipulación de direcciones mac. Se necesitan almenos los primeros 6 digitos (los del OUI) para poder investigar.