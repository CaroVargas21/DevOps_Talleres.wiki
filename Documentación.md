# ***Taller Sistemas Operativos***
## ***Punto 1***

### 1.Buscar
Se buscan los archivos en la carpeta *.sh y se guarda el resultado en el archivo *AlgoTotal.txt* y también se muestra.

```bash

ls *.sh > AlgoTotal.txt | cat AlgoTotal.txt

```
Como resultado se obtienen:

```bash
Algo.sh
Algo2.sh
Test.sh
```
### 2.Crear

Se crea una lista de archivos separados por Enter, guardados en *entrada.in* luego lee el archivo, los lista en la carpeta *file_salida* y lista los archivos creados y guarda en *salida_out.txt* y luego se imprimen los archivos creados.
La ruta del path depende de donde se tiene el archivo *entrada.in*

```bash
#!/bin/bash
path=/home/ubuntu/Repositorios/DevOps_Talleres/Punto_1/entrada.in
while IFS= read -r line
do
    echo "$line"
    touch "$line"
done < $path
echo "-----------------------------------------------------------------"
echo "     Archivos listados : "
echo "-----------------------------------------------------------------"
ls Arc*.txt >salida_out.txt | cat -b salida_out.txt
echo "-----------------------------------------------------------------"
```
El resultado después de ejecutar *./Funcion.sh* : 

```bash
~/Repositorios/DevOps_Talleres/Punto_1/file_salida$ ./Funcion.sh
Archivo1.txt
Archivo2.txt
Archivo3.txt
Archivo4.txt
Archivo3@.txt
-----------------------------------------------------------------
     Archivos listados :
-----------------------------------------------------------------
     1  Archivo1.txt
     2  Archivo2.txt
     3  Archivo3.txt
     4  Archivo3@.txt
     5  Archivo4.txt
-----------------------------------------------------------------

```
### 3.Eliminar

Lee el archivo *entrada.in* se utiliza el patrón [1-2] todos los archivos que tengan este rango de números se borrarán del folder *file_salida*, luego se lista la carpeta *file_salida* y se guarda el resultado en *salida_out2.txt* y se imprime su contenido.

```bash

#!/bin/bash
path=/home/ubuntu/Repositorios/DevOps_Talleres/Punto_1/entrada.in


echo "--------------------"
while IFS= read -r line
do
    if [[ "$line" =~ [1-2] ]]
    then
       $(rm "$line")
       echo $line
    fi

done < $path 


echo "---------------------------------------------------"

ls Ar*.txt >salida_out2.txt
echo "---------------------------------------------------"
echo "Los archivos que quedaron en la salida_out2 son:"
echo "---------------------------------------------------"
cat salida_out2.txt
echo "---------------------------------------------------"

```
Al ejecutar *./Delete* el Resultado es:

```bash
~/Repositorios/DevOps_Talleres/Punto_1/file_salida$ ./Delete
--------------------
Archivo1.txt
Archivo2.txt
---------------------------------------------------
---------------------------------------------------
Los archivos que quedaron en la salida_out2 son:
---------------------------------------------------
Archivo3.txt
Archivo3@.txt
Archivo4.txt
---------------------------------------------------
```

### 4.Renombrar

Del listado anterior se cambia el nombre agregándoles al final -mv.txt, se imprimen con los nuevos nombres.
```bash

#!/bin/bash
path5=/home/ubuntu/Repositorios/DevOps_Talleres/Punto_1/file_salida/salida_out2.txt

while IFS= read -r line ext
do
    touch "$line$ext-mv.txt"

done < $path5
ls Ar*.txt >salida_out3.txt

echo "-------------------------------------------------------"
echo "Los archivos que quedaron en la salida_out3 son:"
echo "-------------------------------------------------------"
find . -maxdepth 1 -name "*-*" -print
echo "-------------------------------------------------------"
```
El resultado al ejecutar *./Rename* es : 

```bash
~/Repositorios/DevOps_Talleres/Punto_1/file_salida$ ./Rename.sh
-------------------------------------------------------
Los archivos que quedaron en la salida_out3 son:
-------------------------------------------------------
./Archivo4.txt-mv.txt
./Archivo3@.txt-mv.txt
./Archivo3.txt-mv.txt
-------------------------------------------------------
```

## ***Punto 2***
Se crea la shell del Menú.

Para ejecutarla debe ejecutar *./Menu_2.sh*
```bash
~/Desktop/Repositorios/DevOps_Talleres (Semillero)$ ./Menu_2.sh

```
Aparecerá el Menú y deberá escribir el número de la opción qué sea elegir y darle Enter.

```bash
- --------------------------------- -
-  Server Name: [Caro]              -
- --------------------------------- -
-  1.Cambiar nombre Servidor        -
- --------------------------------- -
-  2.Cambiar Particion Discos       -
- --------------------------------- -
-  3.Cambiar IP Servidor            -
- --------------------------------- -
-  4.Cambiar tabla de Host          -
- --------------------------------- -
-  5.Agregar Permisos de Firewall   -
- --------------------------------- -
-  6.Editar DNS Server              -
- --------------------------------- -
-  7.Configurar proxy               -
- --------------------------------- -
-  8.Instalacion de docker          -
- --------------------------------- -
-  E. Exit                          -
- --------------------------------- -
Enter your choice [1-8]

```

Cuando se ejecute la opción <1> aparecerá el nombre actual del servidor y deberá escribir el Nombre de Host que desea y darle Enter. 

```bash
----------------------------------------------------------------------------------------
   Nombre Server Actual                :[Caro]
>> Digite el nuevo Hostname EJ: [<NOMBRE>] : Vargas

----------------------------------------------------------------------------------------
```
Luego te verifica el nombre que quedo registrado para el Hostname.

```bash
----------------------------------------------------------------------------------------
Verifique la variable [ preserve_hostname:  true ] en el archivo /etc/cloud/cloud.cfg
--------------------------------------------------------------------------------------
>> Nombre Server Actual: [Vargas]

----------------------------- Fin del Script ------------------------------------------
Press [Enter] key to continue...
```
Cuando se escoge la opción de 2, comienza a mostrar la lista de las particiones actuales que tiene el disco.
```bash
Enter your choice [1-8] 2
------------------------------------------------------------------------------------------------------
|Se listan las particiones del disco, con el fin que pueda evidenciar la particion que desea realizar |
------------------------------------------------------------------------------------------------------
Press [Enter] key to continue...

Disk /dev/loop0: 24.4 MiB, 25571328 bytes, 49944 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop1: 55.62 MiB, 58310656 bytes, 113888 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/xvda: 8 GiB, 8589934592 bytes, 16777216 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: FC1215BA-C631-4EA9-80E5-5ECEF993EF84

Device       Start      End  Sectors  Size Type
/dev/xvda1  227328 16777182 16549855  7.9G Linux filesystem
/dev/xvda14   2048    10239     8192    4M BIOS boot
/dev/xvda15  10240   227327   217088  106M EFI System

Partition table entries are not in disk order.

```
En seguida te pide que insertes el nombre de la zona que deseas particionar y como ejemplo pone */dev/xvda* y luego te pregunta si está seguro de realizar la partición en esa zona, si es así deberá escribir *y* de lo contrario deberá escribir *n*.

Si escoge *n* le aparecerá : 

```bash
 ----------------------
 Cambios no aplicados
 ----------------------
 ----------------------------- Fin del Script ------------------------------------------
```
De lo contrario : 

```bash

Inserte el nombre del disco que desea particionar EJ: [</dev/xvda>] /dev/xvda
Desea realizar la particion del disco "/dev/xvda" (y/n)? y

```
Después de escoger *y* aparecerá una serie de pasos para continuar con la partición, si desea otra opción en el paso 1, puede escribir m y recibirá un menú de opciones diferentes a la partición, pero si desea realizar la partición deberá escribir *n*, en cada paso a medida que se va ejecutando va mostrando un ejemplo de como deberá colocar los datos solicitados.

```bash
------------------------------------------------------------------------------------------------------
paso 1: Debe darle la opción <n> para añadir la nueva partición
------------------------------------------------------------------------------------------------------
paso 2: Debe seleccionar el numero de la partición que va a realizar
------------------------------------------------------------------------------------------------------
paso 3: Debe escoger el primer sector
------------------------------------------------------------------------------------------------------
paso 4: Debe escoger el ultimo sector
------------------------------------------------------------------------------------------------------
paso 5: Debe escoger el espacio del disco
------------------------------------------------------------------------------------------------------
paso 3: Debe insertar <q> si desea salir y no guardar y <w> si desea aplicar la partición permanente
------------------------------------------------------------------------------------------------------

Welcome to fdisk (util-linux 2.34).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

```
Con cada paso deberá darle *Enter* para guardar el dato, el número de partición muestra las disponibles y luego deberá escoger los tamaños que quiere en la partición, si se arrepiente deberá dar *q* en el paso final pero si esta seguro y sea guardar los cambios escriba *w*.  

```bash
Command (m for help): n

Partition number (2-13,16-128, default 2): 2

First sector (34-2047): 34

Last sector, +/-sectors or +/-size{K,M,G,T,P} (34-2047, default 2047): +10


Created a new partition 2 of type 'Linux filesystem' and of size 5.5 KiB.

Command (m for help): w
   
```
Con *sudo fdisk -l* podrá comprobar la partición:

```bash

Device       Start      End  Sectors  Size Type
/dev/xvda1  227328 16777182 16549855  7.9G Linux filesystem
/dev/xvda2      34       44       11  5.5K Linux filesystem
/dev/xvda14   2048    10239     8192    4M BIOS boot
/dev/xvda15  10240   227327   217088  106M EFI System

```
Para ejecutar la opción 3 y hacer el cambio de IP, le mostrará las interfaces actuales que tiene y sus IP, sus máscaras, con el fin de que puede ver los datos antes de configurar las direcciones.

```bash 

Enter your choice [1-8] : 3
A continuacion vera las interfaces, la ip actual, etc..
________________________________________________________________________________________
br-7554421c2ced: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.18.0.1  netmask 255.255.0.0  broadcast 172.18.255.255
        inet6 fe80::42:5eff:febf:4e6a  prefixlen 64  scopeid 0x20<link>
        ether 02:42:5e:bf:4e:6a  txqueuelen 0  (Ethernet)
        RX packets 33  bytes 2120 (2.1 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 30  bytes 3138 (3.1 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        inet6 fe80::42:4cff:fe62:ea89  prefixlen 64  scopeid 0x20<link>
        ether 02:42:4c:62:ea:89  txqueuelen 0  (Ethernet)
        RX packets 2511  bytes 167890 (167.8 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5152  bytes 120032246 (120.0 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 9001
        inet 172.31.82.148  netmask 255.255.240.0  broadcast 172.31.95.255
        inet6 fe80::1089:e9ff:fe98:2379  prefixlen 64  scopeid 0x20<link>
        ether 12:89:e9:98:23:79  txqueuelen 1000  (Ethernet)
        RX packets 131592  bytes 185952305 (185.9 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 10861  bytes 1404799 (1.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0


----------------------------------------------------------------------------------------
```
Le pedirá que dijite la interfaz, como se ve arriba existe la eth0, y luego la nueva dirección IP y su respectiva máscara, al final le mostrará los datos ingresados y le pedirá confirmación para continuar.
```bash
----------------------------------------------------------------------------------------
Digite el nombre de la interfaz EJ: [<eth0>]: eth0
Digite la nueva IP sin espacios, separada por puntos EJ: [<127.31.82.148>] : 127.31.82.149
Digite la mascara sin espacios, separada por puntos EJ: [<255.255.240.0>] : 255.255.240.0
La configuracion es : [IP: "127.31.82.149"] [Interfaz: "eth0"] [Mascara: "255.255.240.0"]
----------------------------------------------------------------------------------------
Desea aplicar los cambios de red (y/n)? y
---------------------------------- Fin del Script ------------------------------------------
Press [Enter] key to continue...

```

Si ejecuta *n* aparecerá lo siguiente: 


```bash
----------------------------------------------------------------------------------------
   Cambios no aplicados
----------------------------------------------------------------------------------------

---------------------------------- Fin del Script ------------------------------------------
Press [Enter] key to continue...

``` 
Para confirmar el cambio de IP ejecute *ifconfig* y en eth0 verá: 

```bash

inet 172.31.82.149  netmask 255.255.240.0  broadcast 172.31.95.255

```

```bash
        4)
        echo "--------------------------------------------------------------------------------------------------------------------------"
        echo "A continuacion podra editar en la tabla los host que necesite añadir"
        echo "--------------------------------------------------------------------------------------------------------------------------"
        echo "Cuando abra el archivo debera insertar al final  la IP y el nombre de la siguiente namera : [<192.168.137.30 k8s-master>] "
        echo "--------------------------------------------------------------------------------------------------------------------------"
        echo -e "Para guadar los cambios debes <Ctrl + X> luego <Y> y <Enter>"
        echo "--------------------------------------------------------------------------------------------------------------------------"
        read -p "Press [Enter] key to continue..." readEnterKey
        sudo nano /etc/hosts
        echo "-------------------------------------------- Fin del Script --------------------------------------------------------------"
        read -p "Press [Enter] key to continue..." readEnterKey
        ;;
```

```bash 
        5)
        InsFW=$(sudo apt install vsftpd)
        #sudo service vsftpd status
        echo "-------------------------------------------------------"
        echo "Si desea habilitar el Firewall escriba : FW1"
        echo "-------------------------------------------------------"
        echo "Si desea ver el estado del Firewall escriba : FW2"
        echo "-------------------------------------------------------"
        echo "Si desea habilitar puerto TCP escriba : FW3"
        echo "-------------------------------------------------------"
        echo "Si desea habilitar puerto UDP : FW4"
        echo "-------------------------------------------------------"
        echo "Si desea habilitar rango puerto TCP escriba : FW5"
        echo "-------------------------------------------------------"
        echo "Si desea habilitar rango puerto UDP escriba : FW6"
        echo "-------------------------------------------------------"
        echo "Si desea probar netstat escriba : FW7"
        echo "-------------------------------------------------------"
        echo "Si desea probar con curl escriba : FW8"
        echo "-------------------------------------------------------"
        read -p "Digite la interfaz : " F
        
        if [ "$F" == "FW1" ]; then
            sudo ufw enable
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW2" ]; then
            sudo ufw status
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        
        if [ "$F" == "FW3" ]; then
            read -p "Digite el puerto EJ: [<22>] : " PTCP
            sudo ufw allow $PTCP/tcp
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW4" ]; then
            read -p "Digite el puerto EJ: [<22>] : " PUDP
            sudo ufw allow $PUDP/udp
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW5" ]; then
            read -p "Digite el rango de puertos TCP EJ: [<30000 32767>] : " PTCP1 PTCP2
            sudo ufw allow $PTCP1:$PTCP2/tcp
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW6" ]; then
            read -p "Digite el rango de puertos UDP EJ: [<30000 32767>] : " PUDP1 PUDP2
            sudo ufw allow $PUDP1:$PUDP2/udp
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW7" ]; then
            read -p "Digite el puerto [<22>]: " P2
            netstat -an | grep $P2
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$F" == "FW8" ]; then
            read -p "Digite la IP y el puerto [<127.168.24.3 22>] : " IP1 P3
            curl -v telnet://$IP1:$P3
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        echo "----------------------------- Fin del Script ------------------------------------------"
        ;;
```

```bash
        6)
        Ins=$(sudo apt install resolvconf)
        echo "-------------------------------------------------------"
        echo "Si desea activar el DNS escriba : D1"
        echo "-------------------------------------------------------"
        echo "Si desea parar el DNS escriba : D2"
        echo "-------------------------------------------------------"
        echo "Si desea conocer el estado del DNS escriba : D3"
        echo "-------------------------------------------------------"
        echo "Si desea restaurar el DNS escriba : D4"
        echo "-------------------------------------------------------"
        echo "Si desea editar el DNS escriba EJ: [<nameserver 8.8.4.4>] : D5"
        echo "-------------------------------------------------------"
        
        read -p "Digite la interfaz : " D
        
        if [ "$D" == "D1" ]; then
            sudo service resolvconf start
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$D" == "D2" ]; then
            sudo service resolvconf stop
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$D" == "D3" ]; then
            Sta=$(sudo service resolvconf status)
            echo $Sta
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$D" == "D4" ]; then
            sudo service resolvconf restart
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if [ "$D" == "D5" ]; then
            sudo nano /etc/resolv.conf
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        if ["$D"!="D1"] || ["$D"!="D2"] || ["$D"!="D3"] || ["$D"!="D4"] || ["$D"!="D5"]; then
            echo "no es una opción aceptable"
            read -p "Press [Enter] key to continue..." readEnterKey
        fi
        read -p "Press [Enter] key to continue..." readEnterKey
        echo "----------------------------- Fin del Script ------------------------------------------"
        ;;
```

```bash
        7)
        echo "A continuacion podra modificar la tabla de proxy"
        echo "Ubique la seccion ## CONFIGURACION DEL PROXY ## e inserte los parametros solicitados"
        
        echo "- --------------------------------- ---------"
        echo " Ejemplo:                                    "
        echo "- --------------------------------- ---------"
        echo "-  1. HTTP_PROXY="10..236.50.83:8080"        "
        echo "- --------------------------------- ---------"       
        echo "-  2. HTTPS_PROXY=" 10..236.50.83:8080 "      "               
        echo "- --------------------------------- ---------"
        echo "-  3. FTP_PROXY=" 10..236.50.83:8080 "       -"               
        echo "- --------------------------------- ---------"
        echo "-  4. NO_PROXY="localhost, 127.0.0.1, "      -"               
        echo "- --------------------------------- ---------"
        
        echo -e "Para guadar los cambios debes <Ctrl + X> luego <Y> y <Enter>"
        read -p "Press [Enter] key to continue..." readEnterKey
        cd /home/ubuntu ; sudo nano .bashrc
        echo "----------------------------- Fin del Script ------------------------------------------"
        ;;
```

```bash
        8)
        echo "-----------------------------------------------------------------------------"
        echo "Instalar docker-compose"
        echo "-----------------------------------------------------------------------------"
        sudo apt-get update
        sudo apt-get install curl
        sudo apt-get install gnupg
        sudo apt-get install ca-certificates
        sudo apt-get install lsb-release
        sudo apt-get install docker-compose-plugin
        sudo docker-compose --version
        read -p "Press [Enter] key to continue..." readEnterKey
        
        sudo apt-get update
        read -p "Press [Enter] key to continue..." readEnterKey
        sudo apt-get install docker.io
        read -p "Press [Enter] key to continue..." readEnterKey
        
        sudo mkdir -p /etc/apt/keyrings 
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
        
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs)         stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
        sudo apt-get update
        read -p "Press [Enter] key to continue..." readEnterKey
        

        echo "-----------------------------------------------------------------------------"
        echo "Instalar docker ce"
        echo "-----------------------------------------------------------------------------"
        sudo apt-get install docker-ce  
        sudo apt-get install docker-ce-cli
        sudo apt-get install containerd.io
        sudo apt-get install docker-compose
        sudo apt-get install docker-compose-plugin
        echo "-----------------------------------------------------------------------------"
        echo "Verificar Version"
        echo "-----------------------------------------------------------------------------"
        docker --version
        echo "-----------------------------------------------------------------------------"
        echo "Iniciar docker con el sistema"
        echo "-----------------------------------------------------------------------------"
        sudo systemctl enable docker
        sudo systemctl start docker
        user=$(whoami)
        sudo usermod -G docker $user
        grep $user /etc/group
        echo "-----------------------------------------------------------------------------"
        echo "folder docker"
        echo "-----------------------------------------------------------------------------"
        folder=/Images
        sudo mkdir -p $folder/$user
        sudo mkdir -p $folder/$user/Data
        sudo chown -R $user:$user $folder/$user
        sudo chown -R $user:$user $folder/$user/Data
        echo "----------------------------- Fin del Script ------------------------------------------"
        ;;
        E)                
        echo "Gracias!"
        exit 0
        ;;
        *)
        echo "Error: Invalid option..."	
        read -p "Press [Enter] key to continue..." readEnterKey
        ;;
        esac
done

```
