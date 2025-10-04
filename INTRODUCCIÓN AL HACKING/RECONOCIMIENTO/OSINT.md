### 1. ¿Qué es OSINT y por qué lo usamos?

OSINT significa Open Source Intelligence o “inteligencia de fuentes abiertas”.
En el pentesting es la primera fase de un ataque ético, donde el objetivo no es explotar nada todavía, sino recopilar información pública sobre la víctima.

Piensa que OSINT es como armar el rompecabezas de tu objetivo con piezas que ya están en Internet. Entre más piezas consigas, más clara se vuelve la foto.

### 2. Recolección de correos electrónicos

Los correos electrónicos son súper importantes porque:

Suelen ser usuarios válidos en paneles de inicio de sesión.

Nos permiten lanzar campañas de phishing.

Ayudan a mapear la organización: saber quién trabaja ahí y en qué rol.

👉 Herramientas que vimos:

Hunter.io → metes un dominio y te da correos asociados.

Intelx.io → busca correos, usuarios y hasta datos filtrados.

Phonebook.cz → especie de directorio de correos de empresas.

Clearbit Connect → plugin para Gmail que da info de contacto en tiempo real.

⚡ Ejemplo: si tu objetivo es empresa.com, puedes encontrar correos tipo juan@empresa.com
### 3. Leaks de credenciales

Aquí hablamos de las **bases de datos filtradas** (o leaks).  
Muchas veces, por errores de configuración o ataques previos, aparecen en Internet listas de usuarios y contraseñas.

Un atacante las usa para:

- Hacer **credential stuffing** (probar esas credenciales en distintos sitios).
    
- Mandar **phishing más creíble** porque ya tiene datos reales.
    
- **Venderlas en el mercado negro**, donde cualquiera las puede comprar.
    

👉 Herramienta que vimos:

- **DeHashed** → metes un correo o dominio y te dice si salió en alguna filtración.
    

⚡ Ejemplo: si _juan@empresa.com_

### 4. Identificación de tecnologías web

Otra parte del reconocimiento es saber **qué tecnologías usa la página**.  
¿Por qué? Porque cada tecnología trae sus **vulnerabilidades típicas**.

👉 Herramientas:

- **WhatWeb** → se corre desde terminal y te dice qué servidor, CMS o frameworks usa un sitio.
    
- **Wappalyzer** → extensión de navegador que te muestra tecnologías al visitar la página.
    
- **BuiltWith.com** → análisis online con información detallada y estadísticas de uso.
    

⚡ Ejemplo: si descubres que la web usa **WordPress 5.6**, ya sabes que puedes buscar exploits públicos de esa versión.

### 5. Reconocimiento de imágenes (OSINT visual)

El OSINT no solo es texto, también puede ser **imágenes**.  
Con una sola foto se puede encontrar información valiosa sobre una persona.

👉 Herramienta que vimos:

- **PimEyes** → reconocimiento facial. Subes una foto y te muestra en qué otras páginas aparece esa cara.
    

Esto sirve para:

- Investigar **acoso o perfiles falsos**.
    
- Buscar **personas desaparecidas**.
    
- Identificar si un supuesto empleado realmente trabaja en una empresa.
    

⚡ Ejemplo: con la foto de perfil de alguien en LinkedIn, podrías encontrar que usa la misma en Facebook, Instagram o foros, uniendo así varias identidades.

### 6. Conexión de todo lo aprendido

Si juntamos todas estas piezas, tenemos un **flujo completo de OSINT**:

1. **Correos electrónicos** → encontramos posibles usuarios.
    
2. **Leaks de credenciales** → verificamos si esos usuarios ya tienen contraseñas filtradas.
    
3. **Identificación de tecnologías web** → vemos qué usa la web para saber dónde atacar.
    
4. **Reconocimiento de imágenes** → unimos identidades digitales (redes sociales, foros, etc.).
    

Con esto, antes de lanzar un solo exploit ya tenemos un **perfil muy completo del objetivo**.  
Esto es lo que diferencia un ataque improvisado de un pentest profesional bien hecho.

---

👉 Nota de maestro: lo más importante aquí es que entiendas que OSINT **no explota vulnerabilidades por sí mismo**, pero te da las llaves para saber dónde y cómo atacar de manera más efectiva.