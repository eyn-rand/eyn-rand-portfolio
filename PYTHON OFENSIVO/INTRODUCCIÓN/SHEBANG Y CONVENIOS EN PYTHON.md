Al igual que en bash, en python necesitamos iniciar cualquier script con shebang para que bash pueda ejecutarlo como un script ejecutable (./script.py), de lo contrario tendriamos que empezar con ==**python3== ejecutable.py**

`#!/usr/bin/env python3`

#!/usr/bin/env busca automáticamente el intérprete en tu sistema, en lugar de usar una ruta fija como /usr/bin/python3.
Esto hace que tu script sea portátil, porque funcionará en cualquier sistema donde Python 3 esté instalado, incluso si la ruta es diferente.
Si quisieras que el script use Python 2, cambiarías a:

`#!/usr/bin/env python2`

### CONVENIOS DE CODIFICACIÓN (PEP 8)

PEP 8 es la guía de estilo oficial de Python. Seguirla hace que el codigo realizado sea claro, consistente y profesional. 


**NOMBRES**

**Variables y funciones**
Todas las variables y las funciones tendran que seguir el **snake_case**

`total_usuarios = 5` %%snake_case en variables%%
`def calcular_suma(a, b):` %%snake_case en función%%
	`return a + b` 


**Constantes**
Todas las constantes deberán ir en **SCREAMING_SNAKE_CASE**

`MAX_INTENTOS = 3` 

**La diferencia principal entre variables y constantes está en el nombre, una variable tiende a almacenar valores que pueden cambiar... mientras que una constante tiene valores fijos. Cabe resaltar que nada impide que una constante no pueda cambiar, sin embargo, al ponerla en mayusculas indicamos que ese valor no debe cambiar**


**Clases**
Todas las clases creadas deberán ir en **CamelCase**

`class MiClase:`
	`pass`

