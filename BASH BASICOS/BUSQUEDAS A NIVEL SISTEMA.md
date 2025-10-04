
Para hacer busquedas a nivel sistema, especialmente cuando estemos haciendo prácticas de Pentesting, va a ser fundamental conocer el comando **find**.

**comando:**
find

**Sintaxis**
`find [ruta] [opciones o condiciones] [acciones]`


- **[ruta]**: dónde buscar (puede ser `/` para todo el sistema o una ruta específica como `/home`, `/etc`, etc.)
- **[opciones/condiciones]**: qué estás buscando (nombre, tipo, permisos, usuario…)
- **[acciones]**: qué hacer con lo que se encuentra (por ejemplo, ejecutarlo con `-exec`, mostrarlo, etc.)

### **Condiciones comunes en Pentesting**

|Opción|¿Qué hace?|
|---|---|
|`-name`|Buscar por nombre exacto (puedes usar comodines)|
|`-iname`|Igual que `-name` pero ignorando mayúsculas/minúsculas|
|`-type`|Buscar por tipo: `f` = archivo, `d` = directorio|
|`-user`|Buscar archivos pertenecientes a cierto usuario|
|`-group`|Buscar archivos de cierto grupo|
|`-perm`|Buscar según permisos (por ejemplo, `777`, `400`, etc.)|
|`-writable`|Buscar archivos o directorios con permiso de escritura|
|`-readable`|Buscar con permiso de lectura|
|`-executable`|Buscar con permiso de ejecución|

ejemplos:

1. Buscar por nombre (cuando olvidamos parte del nombre)
   
   `find / -name 'dex*' 2>/dev/null`

- `/` → busca desde raíz (todo el sistema)
- `'dex*'` → archivos que empiezan con "dex"
- `2>/dev/null` → evita que se muestren errores por falta de permisos

2. Buscar archivos pertenecientes a root
   
   `find / -user root -type f 2>/dev/null`

**¿Qué hace el `*` o "wildcard"?**

El **asterisco (`*`)** sirve como comodín. Significa "cualquier cosa".

- `'dex*'`: todo lo que empieza con `dex`
- `'*dump.sh'`: todo lo que termina en `dump.sh`
- `'*dex*'`: cualquier cosa que contenga `dex` en el nombre