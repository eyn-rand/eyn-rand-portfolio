
##### **1-1**

%%Como siempre tenemos que comenzar el script con el shebang %%

#!/bin/bash

\# CTRL + C

function ctrl_c(){ 
	echo -e "\n\n\[+]Saliendo..."
	exit 1
} 
trap ctrl_c INT

%%Declaramos la función ctrl +c de forma que al presionarlo aplique el echo y el exit 1... El exit 1, es 1, ya que de acuerdo al codigo de estado 1 = error, por el contrario de 0 que significa sin error. Además tenemos que indicar la interrupción. La interrupción ocurre con trap, ya que trap se ocupa para indicar ciertas señales de bash, en este caso elegimos INT (interrupción o sea ctrl +c ) simplemente ahora en lugar de simplemente interrumpir va a capturar la señal ctrl + c y la va a mandar a nuestra función. para que se ejecute \[+] Saliendo...%%

\# Colours
greenColour="\e[0;32m\033[1m"
endColour="\033[0m\e[0m"
redColour="\e[0;31m\033[1m"
blueColour="\e[0;34m\033[1m"
yellowColour="\e[0;33m\033[1m"
purpleColour="\e[0;35m\033[1m"
turquoiseColour="\e[0;36m\033[1m"
grayColour="\e[0;37m\033[1m"

%%Ahora, para poder tener colores en nuestros scripts, tenemos que declararlos con variables para posteriormente hacer más fácil el uso de estos mismos. Para agregar un color se tiene que poner la variable y finalmente cerrar el color con endColour.%%

`\# CTRL + C`

`function ctrl_c(){` 
	`echo -e "\n\n\${redColour}[+]Saliendo..."${endColour}`---> %%se agrega el color%%
	`exit 1`
`}` 
`trap ctrl_c INT`

![[Pasted image 20250817113613.png]]
%%Se pone entre llaves para que bash interprete de mejor manera la instrucción y no cause conflictos. Es una mejor manera para representar variables
EJEMPLO:

nombre="Eyn"
echo "Hola ${nombre}RandSec" ---> BIEN

echo "Hola $nombreRandSec" ----> ERROR NO NOS ENCONTRARÍA LA VARIABLE.%%

Lo siguiente sería importar la lista de maquinas, checamos en la pagina del explorador, vemos el codigo fuente con un **curl https://htbmachines.github.io** y vemos que todo proviene de un bundle.js, por lo que hacemos la misma petición pero, con la ruta de /bundle.js. y la salida la metemos a un archivo (bundle.js) y empleamos ayuda de js-beautify y sponge. 

Las maquinas importadas van a ser fundamentales ya que ese sería nuestra base con las maquinas...

Ahora realizamos el menú de configuración, es decir opciones para poder pasarle banderas de configuración -h, -m,-a, etc..

while getopts "m:h" arg; do %%Sintaxis clásica para poner banderas "m:" m representa la letra de la bandera y los " : " indican que requiere un parametro, por eso, h no tiene : por que no requiere parametro%%
	case $arg in  
		m)
		h) helpPanel;; %% sentenciamos lo que hará cada opción. SE TIENE QUE CERRAR CON " ;; ", todas las sentencias%%
	esac %%cierre de case%%
done%%cierre de do%%

Temos que definir las funciones por ejemplo, helpPanel, ya que cuando se introduzca -h se tiene que llamar a la función. 

function helpPanel(){
	echo -e "\n\[+] Uso:"
	
}

Ahora faltaría la función de -m sin embargo, para eso mejor vamos a utilizar indicadores. Los indicadores son mejores para indicar los diferentes modos de ejecución de un programa

\#indicadores
declare -i parameter_counter=0 %%Declaramos una variable (declare), -i (integer/entero) indicamos que es un número, y le damos el nombre y el valor.%%
while getopts "m:h" arg; do 
	case $arg in  
		m) let parameter_counter+=1;; %%le indicamos que m= parameter_counter+=1. De esa forma, si parametercounter = 0, m = 0+1.%%
		h) helpPanel;; 
	esac 
done

habiendo establecido los indicadores y sentenciado m) pasamos a crear una condición con IF  y ademas asignamos variables para que las banderas reciban argumentos con $GETOPT<

if \[ $parameter_counter -eq 1]; then

else

fi

while getopts "m:h" arg; do 
	case $arg in  
		m) machineName=$OPTARG; let parameter_counter+=1;; %%Creamos una variable donde se va a guardar el argumento que se pase y además se va a establecer el contador en 1%%
		h) ;; 
	esac 
done

Ahora en la condición vamos a hacer que a través de una función llamada searchMachine podamos darle el parametro de la maquina introducida y la busque. Además le indicamos que cualquier otra cosa los rediriga a la función helpPanel

if \[ $parameter_counter -eq 1]; then
  searchMachine $machineName
else
  helpPanel
fi

Declaramos la función searchMachine

function searchMachine(){
	machineName="$1" %%Dado que machineName = al 1er argumento que pase el usuario, y dado que ese argumento es el que recibe $OPTARG automaticamente machineName tendrá el argumento que se pase en -m ya que de ahí se está capturando. %%
	echo "$machineName"
}

Ahora, también vamos a necesitar actualizar la fuente de bundle.js para que cuando haya una nueva maquina, se actualice en nuestro bundle. Para eso vamos a establece una función llamada updateFiles, vamos a establecer una variable global para tomar la url, y además también vamos a crear condiciones para que funcione correctamente.

while getopts "m:uh" arg; do
	case $arg in
		m) machineName=$OPTARG; let parameter_couinter+=1;;
		h);;
		u)let parameter_counter+=2;; %%agregamos )u y ajustamos a que el contador lo marque con 2%%
	esac
done

ahora en la condición:

if \[ $parameter_counter -eq 1 ]; then
	searchMachine $machineName
elif \[ $parameter_counter -eq 2 ]; then %%agregamos una condición para cuando parameter_counter sea 2%%
	updateFiles
else
	helpPanel
fi

Tenemos que crear la función updateFiles. Y necesitamos la variable main_url para poder establecer la url:

`\# Variables globales`

`main_url="https://htbmachines.github.io/bundle.js"`


`function updateFiles(){`
	`curl -s $main_url > bundle.js`
	`js-beautify bundle.js | sponge bundle.js`
`}`

%%Esa es la logica para obtener el bundle.js, pero además necesitamos comprobación, es decir, cuando no se tenga el archivo bundle.js que se descargue, y en caso de tenerlo que verifique si hay alguna diferencia y en caso de que haya alguna diferencia en el codigo, indique que si hay nuevas actualizaciones y se descarguen%%

`function updateFiles(){`
	`if \[ ! -f bundle.js ]; then ` %%En caso de que no exista bundle.js%%
		`tput civis` %%Nos sirve para ocultar el cursor%%
		`echo -e "\n \[+]Descargando archivos necesarios..."`
		`curl -s $main_url > bundle.js`
		`js-beautify bundle.js | sponge bundle.js`
		`echo -e "\n\[+]Los archivos fueron descargados..."`
		tput cnorm %%regresa el cursor %%
	`else` %% En caso de que exista bundle.js%%
		tput civis
		`curl -s $main_url > temp_bundle.js`
		`js-beautify temp_bundle.js | sponge temp_bundle.js`
		`temp_bundle_value=$(md5sum temp_bundle.js) | awk '{print $1}'`
		`original_bundle_value=$(md5sum bundle.js | awk '{print $1}')`
		
			`if [ $temp_bundle_value == $original_bundle_value ]; then`
				`echo -e "\n}[+] No hay actualización"`
				`rm -r temp_bundle.js`
			`else`
				`echo -e "\n[+]Comprobando si hay actualización..."`
				`sleep 2`
				`rm -r bundle.js && mv temp_bundle.js bundle.js`
				`sleep 1`
				`echo -e "\n[+]Todos los archivos se han actualizado..."`
			fi
			tput cnorm
	fi
	
}

%%Ocupamos md5sum para hashear bundle.js, y temp_bundle.js en caso de que sean iguales, no pasa nada y únicamente se elimina el temp_bundle.js. Pero, en caso de que no sean iguales, es decir si hay actualizaciones, eliminamos el bundle.js y lo reemplazamos por temp_bundle.js. Recordemos que al hashear el valor de algo, con el más minimo cambio, el hash cambia.%%
