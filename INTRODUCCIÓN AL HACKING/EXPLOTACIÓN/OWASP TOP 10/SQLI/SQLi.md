
----
- Tags: #Vuln #web #explotación #database #SQLi #OWASPTOP10
---
##### QUÉ ES?

Es una vulnerabilidad donde un atacante controla parte de una consulta SQL enviada a las [[Base de datos]] . Esto ocurre cuando la aplicación mete texto del usuario directamente en una consulta SQL, nosotros como hackers cambiamos esa consulta para ver, borrar o modificar datos de la base SQL. 

Podemos encontrar diferentes tipos de inyección... [[Blind SQLi]],

**La estructura...**

La estructura de una base de datos en general, siempre es 

1. bases de datos
|
2. Tablas
|
3. columnas
|
4. datos

#### PRÁCTICA

1. Instalar Mariadb-server,apache2,php-mysql ([[MariaDB]],[[Apache2]],[[Php-mysql]])

```bash
sudo apt install mariadb-server 
sudo apt install apache2 
sudo apt install php-mysql

sudo systemctl start apache2
sudo sysetmctl start mariadb
```

2. Iniciamos en mariadb con:
   ```bash
   mysql -u root -p
```

3. Ya adentro, lo primero que veremos serán 3 bases de datos ya creadas.
```bash
show databases;
```

4. Podemos usar las diferentes bases usando y mostrar tablas y columnas con:
   ```bash
   use mysql;
   
   show tables;
   
   describe 'user'
   ```
   
![[Pasted image 20250920083830.png]]

Creamos una base de datos.. **checar cheatsheet**

Una vez creada la base de datos, proseguimos a crear nuestro script php para enlazar la base de datos a mysql.

**Creamos un archivo php que se llame practica-sqli.php** *Esto es SQLI BÁSICO* 

```php

<?php
$server = "localhost";
$username = "eyn_rand";
$password = "psswd";
$database = "Randsec";

        //conexión a base de datos
$conn = new mysqli($server, $username, $password, $database);

echo "<br>Bienvenido al laboratorio de SQLi básico: 
      <br>--------------------------------------------------------------------";

$user_query= $_GET['user'];
echo "<br><br>Aquí puedes ir viendo lo que vás poniendo [" . $user_query . "]";

$data = mysqli_query($conn, "select username,id from USERS where id='$user_query'") or die(mysqli_error($conn));
$response = mysqli_fetch_array($data);

echo "<br>---------------------------------------------------<br><br> Aquí ves la respuesta [" . $response['username'] . "]";
?>
```

**CON SANITIZACIÓN** *CREAMOS UN .PHP APARTE*
```php

<?php
$server = "localhost";
$username = "eyn_rand";
$password = "psswd";
$database = "Randsec";

        //conexión a base de datos
$conn = new mysqli($server, $username, $password, $database);

echo "<br>Bienvenido al laboratorio de SQLi básico: 
      <br>--------------------------------------------------------------------";

 //sanitización con real escape string
$user_query= mysqli_real_escape_string($conn, $_GET['user']);
echo "<br><br>Aquí puedes ir viendo lo que vás poniendo [" . $user_query . "]";

$data = mysqli_query($conn, "select username,id from USERS where id=$user_query") or die(mysqli_error($conn));
$response = mysqli_fetch_array($data);

echo "<br>---------------------------------------------------<br><br> Aquí ves la respuesta [" . $response['username'] . "]";
?>
```

**SQLi a ciegas** 

```php

<?php
$server = "localhost";
$username = "eyn_rand";
$password = "psswd";
$database = "Randsec";

        //conexión a base de datos
$conn = new mysqli($server, $username, $password, $database);

echo "<br>Bienvenido al laboratorio de SQLi básico: 
      <br>--------------------------------------------------------------------";

 //sanitización con real escape string
$user_query= mysqli_real_escape_string($conn, $_GET['user']);

$data = mysqli_query($conn, "select username,id from USERS where id=$user_query");
$response = mysqli_fetch_array($data);

if (! isset($response['username'])){
	http_response_code(404);
	}
?>
```


#### CHEATSHEET [[MariaDB]]

```SQL
## 1. Conexión y Bases de Datos
```sql
-- Ver bases de datos
SHOW DATABASES;

-- Usar una base de datos
USE nombre_base;

-- Crear base de datos
CREATE DATABASE nombre_base;

-- Eliminar base de datos
DROP DATABASE nombre_base;

## 2. Tablas

-- Ver tablas
SHOW TABLES;

-- Crear tabla
CREATE TABLE usuarios (
    id INT(32),
    user VARCHAR(50),
    password VARCHAR(100),
);

-- Eliminar tabla
DROP TABLE usuarios;

-- Modificar tabla
ALTER TABLE usuarios ADD COLUMN edad INT;
ALTER TABLE usuarios MODIFY COLUMN nombre VARCHAR(100);
ALTER TABLE usuarios DROP COLUMN edad;

##  3. Consultas básicas

-- Seleccionar todo
SELECT * FROM usuarios;

-- Seleccionar columnas específicas
SELECT nombre, email FROM usuarios;

-- Filtrar con WHERE
SELECT * FROM usuarios WHERE id = 1;
SELECT * FROM usuarios WHERE nombre LIKE 'A%';

-- Ordenar
SELECT * FROM usuarios ORDER BY nombre ASC; -- DESC para descendente

-- Limitar resultados
SELECT * FROM usuarios LIMIT 5;

-- Contar registros
SELECT COUNT(*) FROM usuarios;

-- Valores distintos
SELECT DISTINCT nombre FROM usuarios;

## 4. Insertar Datos

-- Insertar un registro
INSERT INTO usuarios (nombre, email) VALUES ('Juan', 'juan@mail.com');

-- Insertar múltiples registros
INSERT INTO usuarios (nombre, email) VALUES 
('Ana', 'ana@mail.com'),
('Luis', 'luis@mail.com');

## 5. Usuarios
-- Crear Usuario

create user 'eyn_rand'@'localhost' identified by 'psswd';

-- Dar privilegios

GRANT ALL PRIVILEGES ON `Randsec`.* TO 'eyn_rand'@'localhost';

-- ver usuario actual
SELECT CURRENT_USER(), USER();

SELECT user, host FROM mysql.user; #ver varios usuarios|

-- borrar usuario

drop user 'usuario'@'host';

-- Mostrar privilegios para ver usuario. 

SHOW GRANTS FOR 'nombre_usuario'@'localhost';


```
#### CÓMO SE EVITA 

La forma más eficiente y útil para evitar el SQLi es utilizando consultas parametrizadas....Sin embargo, podemos encontrar diferentes metodos por ejemplo 

**real_escape_string**
```php

real_escape_string($conexion, $_get['..'])

```

ejempo: 

```php
$user_query= mysqli_real_escape_string($conn, $_GET['user']);

```


**VULNERABLE**
```bash
$id = $_GET['id'];
$sql = "SELECT * FROM items WHERE id = $id"; 
$result = $pdo->query($sql);
```

Esto es vulnerable a SQLi, en php, id está haciendo siendo guardado y pasado directamente a la variable sql, sin antes haber pasado por un proceso de sanitización, por tanto, cualquier texto que pongamos no será tomado como texto plano, sino como ejecutable incluso. 

**PARAMETRIZADA**
```bash
$id = $_GET['id'];
$stmt = $pdo->prepare("SELECT * FROM items WHERE id = :id");
$stmt->execute(['id' => $id]);
```

Una consulta parametrizada sanitiza la varialbe $id. A través del marcador ":id" 
Se le pasa el valor del usuario al placeholder y no a la base de datos, la base de datos trata al placeholder como dato, nunca como usuario. 

#### EXPLOTACIÓN
##### **LOGICA**

Generalmente para que se acontezca un SQLi es porque en el php que hace la conexión a la base SQL no está debidamente sanitizada. 

Básicamente... - El valor de `$_GET['id']` viene del usuario (entrada externa).Ese valor se **concatena directamente** dentro de la cadena SQL. La base de datos recibe la cadena resultante y la ejecuta como SQL.

```bash
<?php

$server = "localhost";
$username = "eyn_rand";
$password = "root";
$database = "Randsec";

    //conexion a base de datos
$conn = new mysqli($server, $username, $password, $database);

$id = $_GET['id'];

$data = mysqli_query($conn, "select username from users where id='$id'") or die(mysqli_error($conn));

$response = mysqli_fetch_array($data);

echo $response['user'];
?>
```

*PHP BÁSICO QUE OBTIENE  INFO DE BASE DE DATOS*

En el script php anterior la vulnerabilidad se encuentra en el "$id" ya que no hay sanitización, es decir pasa el input, tal cual. Esa query 'select username from....' es lo que se estaría mandando a la DB para hacer la consulta...
![[Pasted image 20250920120721.png]]
![[Pasted image 20250920120735.png]]
La tabla es users donde hay 3 columnas con datos.
![[Pasted image 20250920120928.png]]

Básicamente el "$id" va a ser el qué va a sustituir el 'id' en la searchquery de SQL. 

![[Pasted image 20250920121302.png]]

por detrás lo que está sucediendo es:

![[Pasted image 20250920121347.png]]

**Por qué es importante**

Nosotros como Hackers al encontrar una web vulnerable a SQLi podríamos modificar la lógica por tanto obtener información adicional. 

Ya que la lógica por el backend está en :
```bash
select user from users where id = '1';
```
qué pasaría si nosotros rompemos esa query por ejemplo...
```bash
select user from users where id = '1'';
```

*En SQL " ' " lo ocupamos para delimitar lo que es texto literal todo lo que esté dentro de las comillas* 

Si nosotros por ejemplo en el input ponemos " 1' " el resultado en el backend sería:
```bash
select user from users where id = '1'';
```

Rompe la lógica por mala sintaxis. Pero que pasaría si ponemos 
`' or 1=1; --`
```bash
select user from users where id = '%INPUT';

select user from users where id = '' or 1=1; -- -';

```

Modificamos la lógica de la query. 

![[Pasted image 20250920123903.png]]
*Nos da error por la mala syntaxis, podemos basarnos en error based para saber que hay SQLi*

![[Pasted image 20250920123950.png]]

##### **PASOS A SEGUIR**
###### **Obtención de Columnas iniciales**

Lo primero como atacantes siempre va a ser determinar el número de columnas que hay. 
En nuestro caso únicamente será 1 ya que estamos haciendo 
```bash
select user from users where id = '1'
```

es decir solo estamos pidiendo mostrar "user" que equivale a 1 columna.  

![[Pasted image 20250920124814.png]]

Si quisieramos ver user, password ahora habría 2 columnas...

```bash
select user,password from users where id = '1'
```

![[Pasted image 20250920124913.png]]

De esa forma famos a jugar con **order by 100; -- -**
Order by nos va a permitir determinar cuantas columnas hay. es decir.. 
![[Pasted image 20250920125242.png]]
![[Pasted image 20250920125257.png]]

Cabe resaltar que por ejemplo si intentamos con un número que sea < que el número de columnas nos dará como válido, por tanto tendremos que ir probando. 

![[Pasted image 20250920125606.png]]

![[Pasted image 20250920125621.png]]

![[Pasted image 20250920125652.png]]*error*

**Union Select**

Después de haber determinado cuantas columnas hay, proseguimos a jugar con **union select** para introducir información en la columna, esto nos creará 1 espacio adicional.

La sintaxis es poner NULL , '1,2,3...' ó  "texto" en el espacio donde querramos ver la info, por eso es importante conocer las columnas.

En este caso que hay 2 columnas tenemos que poner 1,2;  para que SQL lo interprete de manera correcta.

![[Pasted image 20250920130757.png]]

Nos agrega 1 fila con los números 1 y 2.. Del lado del navegador es común que no nos permite ver si realmente se están agregando, por tanto en el campo GET (id=1) vamos a poner un número que sea imposible que exista 

![[Pasted image 20250920130944.png]]

Vemos como en id=0 nos muestra el 1. Si cambiamos el 1 por "test" nos lo muestra:

![[Pasted image 20250920131026.png]]

**Aquí está el fallo, porque si ahora ponemos comandos...**

![[Pasted image 20250920131141.png]]

Una vez sabiendo esto podemos listar las bases de datos así como su información para averiguar tablas, columnas, bases de datos, usuarios, etc. 

**Para listar bases de datos**

```bash
union select schema_name from information_schema.schemata
```
Cabe resalta que la sintaxis correcta sería,

```bash
[lo que queremos listar],NULL from information_schema.schemata
```

Esto va a depender de cuantas columnas haya, por ejemplo, si hay 4 columnas lo correcto sería: 
```bash
[lo que queremos listar],NULL, NULL, NULL from information_schema.schemata
```

![[Pasted image 20250920132306.png]]

Para que nos muestre todas las bases en la misma linea podemos usar group_concat o limit 0,1

![[Pasted image 20250920132410.png]] **group_concat(...)

![[Pasted image 20250920132540.png]]**limit 0,1**

limit tenemos que ir iterando por ejemplo limit 1,1:

![[Pasted image 20250920132615.png]]

###### **Obtencion tablas**

Para obtener tablas vamos a ocupar:

```bash

union select table_name,NULL from information_schema.tables where table_schema = 'Randsec'; -- - 
```

![[Pasted image 20250920133653.png]]


###### **Obtención Columnas**

Para obtener las columnas ocupamos:

```bash

union select column_name,NULL from information_schema.columns where table_schema = 'Randsec' and table_name = 'users'; -- - 
```

![[Pasted image 20250920134039.png]]

