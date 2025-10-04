----
- Tags : #redes #firewall #proteeccion 
##### **QUÉ ES?**

A grandes rasgos un firewall es básicamente un software para controlar el tráfico de red y dependiendo a ciertas reglas permite entablar conexiones e intercambiar datos entre equipos. Un IDS es similar, un Intruder Detection System generalmente es un poco más complejo que un firewall. 

Piensa en un firewall como el **guardia de seguridad** en la entrada de un edificio.

- Su trabajo es **detectar comportamientos raros** (muchos intentos de conexión, tráfico extraño, etc.) y bloquearlos.
- Si llegamos de frente, con pasos fuertes y a toda velocidad, el guardia nos detecta fácil.
- Lo que hace Nmap con estas técnicas es **cambiar nuestra manera de caminar, disfrazarnos, o mezclarnos entre la multitud** para que el guardia no se dé cuenta.

##### 1. -f y MTU (`--mtu`)

Aquí lo que hacemos es **partir los paquetes en trozos más pequeños** (cambiando el tamaño máximo de transmisión).

- Imagina que normalmente llevas una caja grande a la entrada del edificio.
- El guardia ya sabe: “esas cajas grandes son de repartidores, revisa bien”.
- Pero si en vez de una caja grande llevas **varias cajitas pequeñas**, quizá no llames la atención.

➡️ Tráfico real: el paquete TCP se divide en fragmentos de tamaño raro (ej: 24 bytes). Algunos firewalls no lo reensamblan correctamente y dejan pasar.  Debe ser múltiplo de 8, de lo contrario Nmap no lo acepta.Útil porque algunos firewalls no manejan bien tamaños extraños.

`nmap -sS --mtu 24 192.168.1.1`    `nmap -sS -f 192.168.1.1`

##### 2. Data Length (`--data-length`)

Aquí **agregamos relleno al paquete**.

- Es como si mandaras una carta, pero dentro pones un pedazo de papel extra que no dice nada.
- La idea es que al firewall se le haga más difícil reconocer que “esa carta” es parte de un escaneo, porque no se ve igual a los patrones típicos.

➡️ Tráfico real: se envían bytes basura dentro del payload TCP/UDP, cambiando la forma en que se ve el paquete. Esto puede engañar a IDS que esperan tamaños típicos de paquetes de escaneo.

`nmap -sS --data-length 50 192.168.1.1`

##### 3. Source Port (`--source-port`)

Aquí jugamos con el **puerto de origen**.
- Imagina que normalmente llegas al edificio por la puerta de “visitas” y siempre te revisan.
- Pero si entras por la puerta de “proveedores” o “bomberos”, quizá el guardia piense: “ah, este tráfico es DNS (53) o HTTPS (443), déjalo pasar”.

➡️ Tráfico real: el paquete va del puerto 53 → destino, en lugar de un puerto aleatorio. Si el firewall está configurado a la ligera, deja pasar. Usar el puerto 53 (DNS) o 443 (HTTPS) puede ayudar a que el firewall lo permita.

`nmap -sS --source-port 53 192.168.1.1`

##### 4. Decoys (`-D`)

 Aquí usamos **señuelos**.

- Es como si 10 personas entran al edificio al mismo tiempo, pero solo una eres tú.
- El guardia ve a todos y no sabe exactamente quién entró de verdad.

➡️ Tráfico real: Nmap envía el mismo paquete desde varias IPs (algunas falsas), así que en los logs del firewall aparecen múltiples atacantes y no se distingue bien quién fue.

`nmap -sS -D 192.168.1.100,192.168.1.101,ME 192.168.1.1`

- “ME” es tu propia IP. El IDS verá múltiples fuentes.  
No siempre es efectivo contra firewalls modernos, pero sigue siendo útil contra sistemas de logging.

##### 6. Spoof-MAC (`--spoof-mac`)

Aquí **cambiamos nuestra dirección MAC**.

- Es como si te pusieras un uniforme falso de “empleado del edificio”.
- El guardia te ve y cree que eres alguien de confianza.

➡️ Tráfico real: el paquete tiene una MAC distinta, como si viniera de otro dispositivo de la red (ej. un router o una impresora). En una red hay algunos equipos que están configurados para permitir conexión directa entre ciertos dispositivos, podemos spoofear la MAC de dichos equipos para ganar conexión. 

`nmap -sS --spoof-mac 0 192.168.1.1`
El `0` genera una MAC aleatoria de proveedor válido.

### 7. Stealth Scan (`-sS`)

Este es el clásico **“paso de ninja”**.

- Normalmente, para entrar al edificio haces:
    1. Dices “hola” (SYN).
    2. El guardia responde “pasa” (SYN-ACK).
    3. Tú dices “gracias” (ACK).
- Eso es una conexión completa.En el **SYN scan**, tú haces solo el paso 1. Si el guardia responde con “pasa” (SYN-ACK), ya sabes que hay alguien detrás de la puerta, y antes de que te vea, te das media vuelta y te vas (mandas un RST).

➡️ Tráfico real: nunca completas la conexión TCP, así que muchos firewalls o logs no lo registran como conexión establecida
Muy útil porque muchos firewalls solo loguean conexiones completas (SYN, SYN-ACK, ACK)1.