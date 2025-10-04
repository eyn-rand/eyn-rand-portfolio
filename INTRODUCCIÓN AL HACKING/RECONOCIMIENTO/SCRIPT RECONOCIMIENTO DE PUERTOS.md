
#!/bin/bash

\# CTRL + C
function ctrl_c(){
    echo -e "\n\n[!]Saliendo..."
    tput cnorm; exit 1
}
trap ctrl_c SIGINT

ports=( $(seq 1 65535) )

function checkPort(){
    (exec 3<> /dev/tcp/$1/$2) 2>/dev/null
     
    if [ $? -eq 0 ]; then
        echo -e "\n[+]Host: $1 Port: $2 (OPEN)"
    fi

    3<&-
    3>&-
}  

if [ $1 ]; then
    for port in ${ports[@]}; do 
        checkPort $1 $port &
    done
else
    echo -e "\n[!] Uso: $0 IP_ADDRESS"
fi

wait


exec 3<> /dev/tcp/$1/$2 → intenta abrir una conexión TCP al host $1 y puerto $2.

Si se logra conectar → salida ($?) será 0.
Si falla → dará error y lo mandas a /dev/null.
Si el puerto está abierto, imprimes el mensaje.
Luego cierras el descriptor 3 (para que no se acumulen conexiones abiertas).
💡 En otras palabras: intentas hacer un mini-3way handshake para ver si alguien responde.