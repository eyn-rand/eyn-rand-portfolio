
---
- Tags: #herramienta #Burpsuite #Bruteforce #web #explotación 
---
##### QUÉ ES

Es un módulo de Burp diseñado para automatizar ataques dirigidos contra aplicaciones web. Su objetivo es probar múltiples combinaciones de datos en las peticiones HTTP para encontrar vulnerabilidades o fallos

Hay diferentes tipos de ataque en el intruder. Una vez seleccionamos los puntos de inserción (boton add) elegimos el ataque

- **Sniper**: prueba un payload por punto de inserción, uno a la vez.
- **Battering ram**: usa el mismo payload en todos los puntos de inserción a la vez.
- **Pitchfork**: combina listas de payloads de manera paralela entre puntos de inserción.
- **Cluster bomb**: combina todas las combinaciones posibles de payloads entre los puntos de inserción.

**IMPORTANTE**
Desactivar la pestaña URL encode en payload options para que los caracteres especiales no se vean afectados en la contraseña.