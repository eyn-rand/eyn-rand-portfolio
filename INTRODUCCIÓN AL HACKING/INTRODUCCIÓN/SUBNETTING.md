# **¿Qué es?**

Es una técnica para dividir una red IP en subredes más pequeñas y manejables. Esto se logra mediante el uso de máscaras de red. Las mascaras de red permiten definir que bits de la dirección IP corresponden a la red y cuales a los hosts. 

Para interpretar una máscara de red se identifican los bits que están en 1. Estos bits representan la porción de la dirección IP que corresponden a la red. En una mascara de red 255.255.255.0 indica que los primeros 3 octetos corresponden a la red y el último al host. 

Cómo asignamos las IP's? Con el CIDR. El CIDR(Classless Inter-Domain Routing) es el metodo que asigna las ip's, cada dirección IP se representa mediante una IP base y una máscara de red, se escriben separadas por una barra " / ". 

Por ejemplo, la dirección IP **192.168.1.1** con una máscara de red de **255.255.255.0** se escribiría como **192.168.1.1/24**. En este caso, la máscara de red **255.255.255.0** tiene **24** bits en “**1**” (los primeros tres octetos), por lo que su notación de prefijo es **/24**.

En función del CIDR, vamos a determinar cuantos hosts se van a repartir. 

https://docs.google.com/spreadsheets/d/1AqRx_UFBl78MJO-Bu15qo3xpFsmGkPfv4uObpBBzniI/edit?pli=1&gid=0#gid=0

1. **Calcular la máscara de red:** Suponiendo que nos dan la IP 192.168.1.0/26. Eso quiere decir que los primeros 26 bits de la dirección IP corresponden a la red y los últimos 6 bits corresponden al host.
   
   **11111111.11111111.11111111.11000000** --> 255.255.255.192
   
   Como ya sabemos los 1 y los 0, significan apagado y encendido. Cada octeto de la máscara de red se compone de 8 bits.  Los últimos 6 bits representan a los hosts. 
   
2. **Calculo del total de hosts**: En este caso, ya que los últimos 6 bits representan al host para descubrir los hosts disponibles elevamos 2⁶ = 64 y le restamos 2, ya que esos 2 están reservados para el broadcast y el network id. 


3. **Calculo del Network ID:** Es la primera dirección IP de una red/subred se utiliza para identificar a la red. Para calcularlo, debemos aplicar la máscara de red a la dirección IP de la red. En este caso, la máscara de red es 255.255.255.192. Convertimos tanto la IP como la máscara a binarios. Una vez teniendolos en binarios. Aplicamos la función "AND" para que compare ambos.  El resultado es la NETWORK ID
   

```
IP:      11000000.10101000.00000001.00000000
Máscara: 11111111.11111111.11111111.11000000
--------------------------------------------
AND:     11000000.10101000.00000001.00000000 → 192.168.1.0
```

De forma sencilla. El Network ID siempre va a ser la primera dirección IP dentro del rango de redes, por ejemplo como sabemos en 192.168.1.0/26 hay 64 hosts -2 (La primera y ultima dirección se les asigna por defecto al broadcast y al network ID) la dirección 192.168.1.0 corresponde a la network ID. También se puede ocupar ipcalc

   
4. La **Broadcast Address** es la dirección de red que se utiliza para enviar paquetes a **todos los hosts de la subred**. Para calcularla, necesitamos saber el **Network ID** y la **cantidad de hosts** disponibles en la subred.
   
   En el ejemplo que estamos trabajando, ya hemos calculado el **Network ID** como **192.168.1.0**. La cantidad de hosts disponibles se calcula como **2^(n) – 2**, donde **n** es la cantidad de bits utilizados para representar la parte de host en la máscara de red. En este caso, **n** es igual a **6**, ya que hay **6** bits disponibles para la parte de **host**.
   
   Para calcular la **Broadcast Address**, debemos asignar todos los bits de la parte del **host** de la dirección IP a “**1**“. En este caso, la dirección IP es **192.168.1.0** y se convierte en binario como **11000000.10101000.00000001.00000000**.
   Para encontrar la dirección **Broadcast**, llenamos con unos la parte correspondiente a los bits de host, es decir, los últimos **6 bits**:
   
   **11000000.10101000.00000001.00111111** (dirección IP con bits de host asignados a “**1**“)
   
   Luego, convertimos este valor binario de regreso a decimal y obtenemos la dirección de Broadcast: **192.168.1.63**. Esta es la dirección a la que se enviarán los paquetes para llegar a todos los hosts de la subred.

**Casos reales y complejos**:

10.10.13.124/19

En el caso de esta ip, vamos a empezar identificando a que grupo pertenece y el número de hosts que va a tener esta red. 
Al haber 8192 hosts disponibles y el número de ip's disponibles en cada bloque es de 256,  nos da 32 bloques. Eso quiere decir que el rango en la ip proporcionada para albergar a los 8192 hosts disponibles va desde la 10.10.0.0 - 10.10.31.255
 ya que 10.10.13.124/19 si está dentro del rango de las 32 por eso la network id es 10.10.0.0
Ya que la submascara determina en donde hay que trabajar, en este caso es en el 3er octeto. (255.255.x.0). Y cómo sabemos que en cada bloque de red hay 32 bloques, entonces, cada 32 bloques, se cambia de red. 

10.10.38.12/19

En esta IP, comenzamos identificando la máscara y el número de hosts. La máscara `/19` equivale a `255.255.224.0`, lo que nos da un total de **8192 direcciones IP por subred**, de las cuales **8190 son hosts válidos**.

Dado que una red `/19` cubre bloques de 8192 direcciones, esto representa un **salto de 32 unidades en el tercer octeto**.  
Por lo tanto, los rangos de red serían:

- `10.10.0.0 – 10.10.31.255` → primer bloque
- `10.10.32.0 – 10.10.63.255` → segundo bloque
- etc.

La dirección `10.10.38.12` **no se encuentra dentro del primer bloque**, ya que el valor `38` en el tercer octeto **está fuera del rango 0–31**.  
Sin embargo, **sí pertenece al segundo bloque**, que abarca desde `10.10.32.0` hasta `10.10.63.255`.

Por lo tanto, la **Network ID** de `10.10.38.12/19` es **`10.10.32.0`**


13.13.13.13/13

En este caso, calculamos la máscara de red, que equivale a **255.248.0.0** Esta máscara nos da un total de **524,288 direcciones IP**, de las cuales **524,286** son válidas para hosts (se descartan la dirección de red y la de broadcast). 
Para llegar de 13.0.0.0 a 13.1.0.0 se deben recorrer **todas las combinaciones posibles del tercer y cuarto octeto**, es decir:

**256×256=65,536 IPs**
 
y si dividimos la cantidad de **IP'S totales (524,288) / las combinaciones para llegar a 13.1 (65,536)** nos da **8** (524,288/65,536=8). Por tanto, el primer bloque corresponde desde **13.0.0.0 - 13.7.255.255**. 

==**La forma más sencilla para calcular el tamaño de bloque es simplemente restar 256-x, siendo x el valor de mascara de subred.  En este caso... 255.248.0.0, sabiendo que la distribución de la subred de la clase A es 255.x.0.0.**== 

**256-248 = 8**

==**Por lo tanto, sabemos que en el 2do octeto, cada 8 unidades, cambia de bloque, es decir de red.**== 

Ya que la ip 13.13.13.13/13 no entra en el primer bloque entonces, entra en el segundo ya que el segundo abarca de 13.8.0.0 - 13.15.255.255

# **METODO "RÁPIDO"**

Para este metodo tenemos que trabajar con bits. 
Primero convertimos la IP a binario.
**comando:**
echo "obase=2; 192" | bc 
echo "obase=2; 112" | bc 
echo "obase=2; 114" | bc 
echo "obase=2; 29" | bc 
(Cuando no se nos den 8 bits tenemos que agregarle los 0 faltantes al inicio, como en 29 y 112)

![[Pasted image 20250806150130.png]]

Una vez teniendo convertido todo a bits calculamos la mascara (/13) como es /13 quiere decir que los primeros 13 bits corresponden a la red, por tanto, contamos 13 bits y los ponemos en 1, a partir de la 14, todo en 0.

Para obtener el network ID, tenemos que hacer una comparación entre la mascara y la ip, es decir las coincidencias entre 1's = 1, todo lo demás = 0. 

![[Pasted image 20250806150549.png]]

Ahora proseguimos a obtener la broadcast address, para hacerlo lo primero tenemos que restar la máscara a 32, es decir 32-13= 19, por tanto, los primeros 13 bits, los dejamos igual que la network id, y los últimos 19 los ponemos todos en 1. 

![[Pasted image 20250806150828.png]]

Por último para pasar a decimal (10), ocupamos

**comando:**

echo "ibase=2; 01110111" | bc