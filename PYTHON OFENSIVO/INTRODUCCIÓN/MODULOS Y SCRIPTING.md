
Como bien sabemos un script es un codigo que creamos destinado a ejecutar diversas instrucciones. En este caso un archivo **.py** que ejecutamos directamente...  

**script.py**

`#!/usr/bin/env python3`

`def saludar():`
	`print ("hola mundo")`

`saludar()`

Si corremos script.py con  **./script.py**
se ejecutaría directamente y por tanto se mostraría en pantalla "hola mundo"...

Ahora bien, qué es un módulo? Un módulo es también un archivo **.py**, sin embargo, su intención principal es ser importado en otro script o proyecto en lugar de ejecutarse por si solo... 

**Como ya sabemos script.py tiene una función llamada saludar entonces si en otro archivo lo importamos como modulo y ejecutamos la función saludar correría el script no como un script, sino como un módulo** 

**nuevo_script.py**

`#!/usr/bin/env python3`

`import script`

La salida sería la misma "hola mundo" sin embargo, aquí no estamos ocupando el script, sino, que lo estamos ocupando como módulo. 

### BUENA PRÁCTICA

Una buena práctica para que el script pueda servir tanto como script como módulo, incluiremos en nuestro script...
``
`if __name__ == "__main__":`
	`saludar()`
%%Esto hará que corra saludar() únicamente si se ejecuta como script%%

