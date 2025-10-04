
El modelo OSI es una forma de entender como se comunican las computadoras a través de una red. Este modelo es esencial ya que permite que dispositivos muy distintos puedan comunicarse ya que al final toda esta comunicación se reduce a binarios. 

Este modelo está dividido en 7 capas:

Veamoslo como enviar una carta...

- **Capa 7 – Aplicación**:  
    Tú escribes la carta → esto es usar una aplicación (ej. navegador web).
    
- **Capa 6 – Presentación**:  
    Escribes en español -> la encriptas o la comprimes, se codifica, se decodifica en general se traduce.
    
- **Capa 5 – Sesión**:  
    Vas a la oficina de correos y abres una sesión/envío con tu amigo.
    
- **Capa 4 – Transporte**:  
    Decides si usar un camión (TCP, Un cartero en bicicleta, confiable) o una paloma (UDP, más rápida pero sin garantía).
    
- **Capa 3 – Red**:  
    Anotas la dirección de tu amigo (IP).
    
- **Capa 2 – Enlace de datos**:  
    Pones el remitente (MAC) y aseguras que no haya errores en el sobre.
    
- **Capa 1 – Física**:  
    La carta viaja por la carretera, tren, avión, etc. (cables, señales, Wi-Fi).

MODELO OSI:

1. **Capa física**: Es la capa más baja del modelo OSI, que se encarga de la transmisión de datos a través del medio físico de la red, como cables de cobre o fibra óptica.
    
2. **Capa de enlace de datos**: Esta capa se encarga de la transferencia confiable de datos entre dispositivos en la misma red. También proporciona funciones para la detección y corrección de errores en los datos transmitidos.
    
3. **Capa de red**: La capa de red se ocupa del enrutamiento de paquetes de datos a través de múltiples redes. Esta capa utiliza direcciones lógicas, como direcciones IP, para identificar dispositivos y rutas de red.
    
4. **Capa de transporte**: La capa de transporte se encarga de la entrega confiable de datos entre dispositivos finales, proporcionando servicios como el control de flujo y la corrección de errores.
    
5. **Capa de sesión**: Esta capa se encarga de establecer y mantener las sesiones de comunicación entre dispositivos. También proporciona servicios de gestión de sesiones, como la autenticación y la autorización.
    
6. **Capa de presentación**: La capa de presentación se encarga de la representación de datos, proporcionando funciones como la codificación y decodificación de datos, la compresión y el cifrado.
    
7. **Capa de aplicación**: La capa de aplicación proporciona servicios para aplicaciones de usuario finales, como correo electrónico, navegadores web y transferencia de archivos.



En un ejemplo real: Conexión Android-lavadora

- **App (Capa 7)**: Envía “iniciar ciclo” vía HTTP o MQTT.
    
- **Capa 4**: Usa TCP para asegurar que el comando llegue.
    
- **Capa 3**: Usa la IP local de la lavadora (ej. 192.168.1.50).
    
- **Capa 1–2**: Pasa por Wi-Fi, se entrega a la lavadora vía su MAC.