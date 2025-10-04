##### Eliminación de VPN

1. **Dar de baja e iniciar Interfaz de forma manual**
   
   sudo ip link set tun0 down %%Da de baja la interfaz%%
   sudo ip link set tun0 up %%Da de alta la interfaz%%
   
   (No siempre reconfigura la ip ni rutas)
   
2. **Eliminar la interfaz**
   
   sudo ip link delete tun0 %%Elimina la interfaz de la tabla del sistema, para volver a iniciar se deverá conectar a la VPN nuevamente%%
   
3. **Reiniciar la VPN (más limpio)**
   
   sudo systemctl restart openvpn

##### **Liberar y renovar IP**

sudo dhclient -r eth0 %%Libera la IP actual%%
sudo dhclient eth0 %%Solicita una ip nueva%%

##### **Mostrar sockets de linux**
muestra una lista detallada de los puertos TCP abiertos. 

ss -nltp

-n : mostrar direcciones y puertos.
-l : mostrar solo sockets en escucha (puertos abiertos).
-t : mostrar sockets TCP
-p : mostrar el proceso

##### **Activar y configurar ssh**

sudo apt-update
sudo parrot-upgrade %%Actualización del sistema%%
sudo apt install openssh-server -y %%instalar ssh%%


sudo systemctl enable ssh --now%%Activación ssh%%
sudo systemctl status ssh %%Verificar activación%%

###### **TRANSFERENCIA DE ARCHIVOS SCP**

scp archivo.txt victim@ip:/tmp/ %%De maquina local a /tmp en victima%%

scp victim@ip:/etc/passwd /home/nuesto/directorio%%De la victima a nuestro directorio%%

scp -r carpeta/ victim@ip:/home/

