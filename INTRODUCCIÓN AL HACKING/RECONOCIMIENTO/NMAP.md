**Nmap** es una herramienta de **escaneo de red** gratuita y de código abierto que se utiliza en pruebas de penetración (pentesting) para explorar y auditar redes y sistemas informáticos.

Con Nmap, los profesionales de seguridad pueden identificar los **hosts** conectados a una red, los **servicios** que se están ejecutando en ellos y las **vulnerabilidades** que podrían ser explotadas por un atacante. La herramienta es capaz de detectar una amplia gama de dispositivos, incluyendo enrutadores, servidores web, impresoras, cámaras IP, sistemas operativos y otros dispositivos conectados a una red.

Asimismo, esta herramienta posee una variedad de funciones y características avanzadas que permiten a los profesionales de seguridad adaptar la misma a sus necesidades específicas. Estas incluyen técnicas de escaneo agresivas, capacidades de scripting personalizadas, y un conjunto de herramientas auxiliares que pueden ser utilizadas para obtener información adicional sobre los hosts objetivo.

# **CÓMO FUNCIONA?**

1. **Envía paquetes** a varios puertos.
2. Espera una **respuesta**:
	-  Si responde positivamente, el puerto está **abierto**.
    - Si no hay respuesta, puede estar **cerrado** o **filtrado** (por un firewall).
3. Basado en la respuesta, **adivina** qué servicio está escuchando ahí (puede usar técnicas de banner grabbing o scripts NSE)

# **FLAGS MÁS COMUNES**

1. **Descubrimiento de puertos**

| Flag  | Función                               | Ejemplo                      |
| ----- | ------------------------------------- | ---------------------------- |
| `-p`  | Especificar puertos                   | `-p 22,80,443` o `-p 1-1000` |
| `-F`  | Escaneo rápido (solo puertos comunes) | `nmap -F 192.168.1.1`        |
| `-p-` | Escanea **todos** los 65535 puertos   | `nmap -p- 192.168.1.1`       |
2.  **Tipos de escaneo de puertos (TCP/UDP)**

| Flag          | Tipo de escaneo        | Descripción                                                                                                                                                                                                                                  |
| ------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <br>`-sS`<br> | TCP SYN (stealth scan) | Escaneo "sigiloso", no establece conexión completa. Rápido y menos detectable.                                                                                                                                                               |
| `-sT`         | TCP connect            | Escaneo estándar, realiza conexión completa (menos sigiloso).                                                                                                                                                                                |
| `-sU`         | UDP scan               | Escanea puertos UDP. Más lento y menos confiable.                                                                                                                                                                                            |
| `-sA`         | ACK scan               | Detecta firewalls. No detecta puertos abiertos.                                                                                                                                                                                              |
| `-sN`         | Null scan              | Envía paquetes TCP **sin ningún flag** (ni SYN, ni ACK, ni FIN... nada). Algunos sistemas pueden responder distinto si el puerto está **cerrado**, lo que permite inferir cuáles están **abiertos o filtrados**.                             |
| `-sF`         | FIN scan               | Envía un paquete TCP con solo el flag **FIN** activado, que en condiciones normales sirve para cerrar una conexión.<br>Si el puerto está **cerrado**, se responde con **RST** (reset). Si está **abierto o filtrado**, **no hay respuesta**. |
| `-sX`         | XMAS scan              | Envía un paquete TCP con los flags **FIN, PSH y URG** encendidos (como un "árbol de Navidad encendido"). También se basa en la interpretación de **no-respuesta = abierto/filtrado**.                                                        |
**Los últimos 3 son escaneos evasivos usados para evadir IDS/IPS. Escaneos "raros".**

3. **Detección de servicios y versiones** 

| Flag  | Función                                     | Ejemplo                |
| ----- | ------------------------------------------- | ---------------------- |
| `-sV` | Detección de versiones de servicios         | `nmap -sV 192.168.1.1` |
| `-A`  | Detección agresiva (OS, versiones, scripts) | `nmap -A 192.168.1.1`  |


