Vim es un editor de texto basado en diferentes modalidades. Es decir no únicamente sirve para escribir texto, puedes hacer muchas otras acciones dependiendo del modo en el que se encuentre. 

- **Normal mode (modo normal)** – Navegación y comandos.

	- Es el modo por defecto al abrir Vim.
	-  Desde aquí puedes borrar, copiar, moverte, etc.

- **Insert mode (modo insertar)** – Escribes texto.
    
    - Entras con `i`, `a`, `o`, etc.
    - Sales con `ESC`

- **Visual mode (modo visual)** – Seleccionas texto.
    
    - Entras con `v`, `V` o `Ctrl+v`.
        
- **Command mode (modo comando)** – Escribes comandos como guardar, salir, etc.
    
    - Entras con `:` desde modo normal.

# **COMANDOS**

**DIFERENTES MODOS**

| Comando    | Acción                            |
| ---------- | --------------------------------- |
| `i`        | Insertar antes del cursor         |
| `a`        | Insertar después del cursor       |
| `o`        | Nueva línea debajo                |
| `ESC`      | Salir al modo normal              |
| `:`        | Entrar al modo comando            |
| `v`        | Modo visual carácter por carácter |
| `V`        | Modo visual por línea             |
| `Ctrl + v` | Modo visual por bloque (columnas) |
**MOVIMIENTOS DE CURSOR EN MODO NORMAL**

|Comando|Acción|
|---|---|
|`h` / `l`|Izquierda / Derecha|
|`j` / `k`|Abajo / Arriba|
|`w` / `b`|Adelante / Atrás por palabra|
|`0`|Inicio de línea|
|`$`|Fin de línea|
|`gg`|Ir al principio del archivo|
|`G`|Ir al final del archivo|
|`:n`|Ir a la línea `n`|
**EDICIÓN**

|Comando|Acción|
|---|---|
|`x`|Borrar carácter|
|`dd`|Borrar línea completa|
|`d$`|Borrar hasta el final de la línea|
|`dw`|Borrar palabra|
|`yy`|Copiar (yank) línea|
|`p` / `P`|Pegar debajo / encima del cursor|
|`u`|Deshacer|
|`Ctrl + r`|Rehacer|
|`~`|Cambiar mayúscula ↔ minúscula|
**BUSQUEDA**

| Comando   | Acción                            |
| --------- | --------------------------------- |
| `/texto`  | Buscar `texto` hacia adelante     |
| `?texto`  | Buscar `texto` hacia atrás        |
| `n` / `N` | Siguiente / anterior coincidencia |
**REEMPLAZO**

|Comando|Acción|
|---|---|
|`:s/viejo/nuevo/`|Reemplazar en línea actual|
|`:%s/viejo/nuevo/g`|Reemplazar en todo el archivo|
|`:%s/viejo/nuevo/gc`|Reemplazar todo con confirmación|
|`:5,10s/x/y/g`|Reemplazar solo entre líneas 5 y 10|

## ¿Qué es una macro en Vim?

Una **macro** es una grabación de comandos que ejecutas en modo normal (movimientos, ediciones, búsquedas, etc.) para luego **repetirlos automáticamente**.

**¿Cómo grabar una macro?**

Desde **modo normal (`ESC`)**, sigue estos pasos:

PASO A PASO:

1. **`q<registro>`** → Comienza a grabar.
    
    - Ejemplo: `qa` → Graba en el registro `a`.
        
2. Ejecuta los comandos que quieras grabar (pueden ser `dd`, `p`, `w`, `j`, `A`, etc.)
    
3. **`q`** → Termina la grabación.
    

Ahora tu macro está guardada en el registro `a`.

**¿Cómo reproducir la macro?**

- **`@a`** → Ejecuta la macro del registro `a`.
    
- **`@@`** → Repite la última macro usada.
    

También puedes repetirla varias veces:

- **`10@a`** → Ejecuta la macro `a` 10 veces.
