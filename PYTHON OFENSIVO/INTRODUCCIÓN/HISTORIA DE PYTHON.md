### Historia y creador

- Creado por **Guido van Rossum** en 1991.
- Nació como evolución del lenguaje **ABC**, con la intención de mantener su simplicidad pero ser más poderoso y flexible.

Python es un lenguaje de programación de alto nivel, lo que significa que su sintaxis se parece más al lenguaje humano que al lenguaje máquina. Esto lo hace fácil de leer y escribir.

Es interpretado, es decir, no necesitas compilar tu código para ejecutarlo; Python lo hace línea por línea. Esto permite probar ideas rápidamente y facilita la depuración.

Además, Python tiene una filosofía de diseño que busca claridad y simplicidad, lo que hace que los programas sean más legibles y fáciles de mantener.

Python dentro de sus documentos tiene un "Zen", básicamente son principios que guían como escribir codigo en python.

- Lo bello es mejor que lo feo, es decir... Codigo limpio y legible siempre que sea posible
- Explicito es mejor que implicito... Es mejor que el codigo deje claro lo que hace, sin importar que sea más largo
- Si la implementación es dificil de explicar es una mala idea... El codigo debe ser comprensible

Estos principios vienen del PEP 20, Donde se encuentra el ZEN de python.

En resumen... Python es un lenguaje "fácil" de aprender, potente y versátil. Su diseño y comunidad fomentan codigo limpio, colaborativo y eficiente. 

## Diferencias entre Python 2 y Python 3

Python 2 y Python 3 son versiones del mismo lenguaje, pero **Python 3 es la versión moderna** y recomendada, mientras que Python 2 ya **no recibe soporte** desde 2020.

Aquí están las diferencias más importantes:

| Característica          | Python 2                     | Python 3                        |
| ----------------------- | ---------------------------- | ------------------------------- |
| **Print**               | `print "Hola"` (declaración) | `print("Hola")` (función)       |
| **División de enteros** | `5 / 2 = 2` (entera)         | `5 / 2 = 2.5` (flotante)        |
| **Cadenas de texto**    | ASCII por defecto            | Unicode por defecto             |
| **Librerías**           | Muchas ya obsoletas          | Librerías actualizadas y nuevas |
| **Soporte**             | Fin de soporte en 2020       | Soporte activo y mejoras        |
## PIP2 y PIP3

PIP es la herramienta que **gestiona paquetes y librerías** en Python. Cada versión de Python tiene su propio PIP:

- **PIP2:** para Python 2

Para instalar python2 es necesario hacerlo con:

`wget https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tgz`

`tar xvf Python-2.7.18.tgz`
`cd Python-2.7.18`

`./configure --enable-optimizations`
`make`
`sudo make install`

**PARA PIP**

`curl https://bootstrap.pypa.io/pip/2.7/get-pip.py -o get-pip.py`
`python get-pip.py`



- **PIP3:** para Python 3

Para instalar python3 :

`sudo apt update`
`sudo apt install python3`

**Funciones principales:**

- Instalar librerías: `pip install nombre_paquete` o `pip3 install nombre_paquete`
- Asegurar compatibilidad con la versión de Python que estás usando.

 **Buenas prácticas:**

- Usar **ambientes virtuales** (`venv`) para proyectos separados y evitar conflictos de dependencias.
- Siempre usar **pip3** si trabajas con Python 3.