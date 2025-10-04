
### TIPOS NÚMERICOS,CADENAS Y BOOLEANOS

Como ya sabemos en Python hay Variables y Constantes... pero, también podemos encontrar diferentes tipos de datos. Los tipos de datos son categorias que van a definir el tipo de valor que almacena una variable o constante. 

`EDAD = 20` %%Entero (int)%%

`EDAD = "20"` %%Cadena de texto (str)%%

`ALTURA = 1.75` %%Número decimal (float)%%

`ES_MAYOR = True` %%Valor Booleano (bool)%%

En python, no podemos mezclar diferentes tipos de datos en una misma expresión es decir, no podríamos combinar una str + int. Para eso tendríamos que usar (f) o hacer un casting...

![[Pasted image 20250911144615.png]]

![[Pasted image 20250911144637.png]]

Hay un tipo de valor al que se le denomina casting. Python no lo representa tal cual, sin embargo, el valor type casting hace alusión a forzar una variable a un tipo de dato...

**EDAD = float(20)**

En este caso python convertirá 20 a float, es decir nos arrojará 20.0 Lo podemos hacer básicamente con diferentes tipos, int, str, float... 

![[Pasted image 20250911114343.png]]

![[Pasted image 20250911114515.png]]

En el script anterior...

![[Pasted image 20250911144833.png]]

![[Pasted image 20250911144848.png]]

### LISTAS

En python podemos hacer listas que almacenen diferentes datos. 

`numeros_pares = [2, 4, 6, 8, 10]` %%suponiendo que es una variable, por eso en snake case minuscula%%

`NOMBRE_ALUMNOS = ["ANA", "LUIS", "PEDRO"]`


Las listas pueden contener N cantidad de datos, y hay que tomar en cuenta que en las listas siempre tenemos que tomar en cuenta la posición en la que se encuentra cada elemento. Los elementos van a venir desde el 0...

**Ejemplo:**

`NOMBRE_ALUMNOS = ["ANA", "LUIS", "PEDRO"]`

Ana = [0]

Por tanto... si Luis = 1 y Pedro = 2 

![[Pasted image 20250911142934.png]]

![[Pasted image 20250911142946.png]]

Para añadir algo a la lista podríamos jugar con **.append**... Cabe resaltar que append únicamente acepta 1 argumento. En caso de que querramos añadir más de 1 elemento a la lista usariamos .extend...

![[Pasted image 20250911143633.png]]

![[Pasted image 20250911143646.png]]

%%Ocupamos print(f"....") ocupar expresiones regulares dentro de una string, en este caso el salto de linea \n similar a -e en bash al utilizar echo, sin embargo, en python podemos usarlo también para combinar diferentes tipos de datos.%% 

Si queremos añadir más de 1 elemento a la lista necesitamos usar **.extend** ó **+=** ... básicamente es extender la lista con otra lista. Por eso será necesario que extend vaya en formato de lista...

![[Pasted image 20250911145512.png]]

![[Pasted image 20250911145640.png]]


%%si usaramos += quedaría como **NOMBRES_ALUMNOS += \["Rogelio", "Alan"]**%%

Si quisieramos iterar por una lista... lo más recomendable es usar un bucle. 
Por ejemplo..

![[Pasted image 20250911150419.png]]

![[Pasted image 20250911150433.png]]

Como vemos, la lista está en desorden, podríamos ordenarla usando **sorted(...)**

![[Pasted image 20250911150641.png]]
![[Pasted image 20250911150653.png]]

Y si quisieramos contar el número de elementos que hay en una lista podríamos usar {len(..)}
![[Pasted image 20250911150915.png]]
![[Pasted image 20250911150927.png]]


Cuando hablamos de listas, también puede que únicamente querramos ver un rango de elementos por ejemplo, talvez únicamente querramos ver los primeros 3 elementos... 

![[Pasted image 20250911174037.png]]

mi_lista está conformado por números del 0-10, cuando pasamos el comando para ver los elementos desde la posición/indice 0-3 nos daría cómo resultado 0,1,2 ya que esos son los 3 elementos desde la posición 0. Entonces...

![[Pasted image 20250911174642.png]]

Ana está en la posición **0** y Rob está en la posición/indice **2**, siempre hay que asumir en cuanto la posición y él número de elementos, basícamente es de la posición 0 al elemento 3. 

Ana = posición 0
Fede = posición 1
Rob = posición 2

Si quisieramos ver desde el elemento ubicado en la posición/indice número 2 hasta el elemento 5 **\[2:5]** 
![[Pasted image 20250911175634.png]]
Rob = posición 2
Benito = 5to Elemento. 

Si lo queremos ver de otra forma con posiciones/indices...

lista\[inicio:fin]  %%incluye inicio, excluye fin%%

![[Pasted image 20250911180223.png]]

1 = p.0
2 = p.1
3 = p.2
4 = p.3
5 = p.4

De la posición 0-3, es por eso que el "4" no se muestra... porque se excluye. Si quisieramos ver la posición 3 o sea el "4" tendriamos que poner 0:4.
También podríamos simplemente usar negativos... (-1,-2,-3)

Cuando usamos negativos se empieza a contar de derecha a izquierda... 

![[Pasted image 20250911181457.png]]

![[Pasted image 20250911181536.png]]

Podemos insertar nuevos elementos a las listas usando **.insert** primero indicando la el indice donde queremos meter el nuevo elemento, seguido del nuevo elemento. 

![[Pasted image 20250911182001.png]]

en el indice -1 encontramos el "5" entonces 'elemento nuevo' pasa a reemplazar al 5.  Hay que tomar en cuenta que siempre que reemplacemos un indice con otro en este caso el indice 4 ó -1, desplaza al original hacía la derecha... en este caso 'elemento nuevo' sería ahora -2 o 4. 

si quisieramos ahora, eliminar algun elemento del indice, podríamos usar **.pop()**
pop sin argumento va a eliminar el último elemento de la lista... 
![[Pasted image 20250911182839.png]]

También podríamos indicarle a pop un indice para que lo borre:

![[Pasted image 20250911183052.png]]

El "3" está en el indice 2 por lo que lo elimina. 

Cuando trabajamos con listas, a menudo vamos a querer conocer el indice en el cuál se encuentra algún elemento... para eso vamos a utilizar **.index()**. Dentro de .index pasamos el valor del elemento del cual queremos conocer el indice y nos lo da. 

![[Pasted image 20250911183355.png]]

![[Pasted image 20250911183627.png]]}

### OPERADORES

En Python contamos con diferentes operadores para realizar diferentes operadores... 

**ARITMETICOS**

|Operador|Significado|Ejemplo|Resultado|
|---|---|---|---|
|`+`|Suma|`5 + 3`|`8`|
|`-`|Resta|`5 - 3`|`2`|
|`*`|Multiplicación|`5 * 3`|`15`|
|`/`|División flotante|`5 / 2`|`2.5`|
|`//`|División entera (floor)|`5 // 2`|`2`|
|`%`|Módulo (residuo)|`5 % 2`|`1`|
|`**`|Potencia|`5 ** 2`|`25`|

**COMPARACIÓN**

|Operador|Significado|Ejemplo|Resultado|
|---|---|---|---|
|`==`|Igual|`5 == 5`|`True`|
|`!=`|Distinto|`5 != 3`|`True`|
|`>`|Mayor que|`5 > 3`|`True`|
|`<`|Menor que|`5 < 3`|`False`|
|`>=`|Mayor o igual|`5 >= 5`|`True`|
|`<=`|Menor o igual|`3 <= 5`|`True`|

**LÓGICOS**

|Operador|Significado|Ejemplo|Resultado|
|---|---|---|---|
|`and`|Y lógico (ambos True)|`(5 > 3 and 2 < 4)`|`True`|
|`or`|O lógico (al menos uno True)|`(5 > 3 or 2 > 4)`|`True`|
|`not`|Negación lógica|`not(5 > 3)`|`False`|

**ASIGNACIÓN**

| Operador | Equivale a | Ejemplo              |
| -------- | ---------- | -------------------- |
| `=`      | x = y      | `a = 5`              |
| `+=`     | x = x + y  | `a += 3` → `a = 8`   |
| `-=`     | x = x - y  | `a -= 2` → `a = 6`   |
| `*=`     | x = x * y  | `a *= 2` → `a = 12`  |
| `/=`     | x = x / y  | `a /= 3` → `a = 4`   |
| `//=`    | x = x // y | `a //= 3` → `a = 1`  |
| `%=`     | x = x % y  | `a %= 2` → `a = 0`   |
| `**=`    | x = x ** y | `a **= 2` → `a = 25` |