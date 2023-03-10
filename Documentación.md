# ***Taller Sistemas Operativos***
## ***Punto 1***

#### 1.Buscar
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
#### 2.Crear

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
#### 3.Eliminar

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

#### 4.Renombrar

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
-  2.Cambiar Partición Discos       -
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
#### 1. *Cambiar nombre Servidor*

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
#### 2. *Cambiar Partición Discos*

Cuando se escoge la opción de <2>, comienza a mostrar la lista de las particiones actuales que tiene el disco.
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
#### 3. *Cambiar IP Servidor*

Para ejecutar la opción <3> y hacer el cambio de IP, le mostrará las interfaces actuales que tiene y sus IP, sus máscaras, con el fin de que puede ver los datos antes de configurar las direcciones.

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
Le pedirá que digite la interfaz, como se ve arriba existe la eth0, y luego la nueva dirección IP y su respectiva máscara, al final le mostrará los datos ingresados y le pedirá confirmación para continuar.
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
Para confirmar el cambio de IP ejecute *ifconfig* y en *eth0* verá: 

```bash

inet 172.31.82.149  netmask 255.255.240.0  broadcast 172.31.95.255

```

#### 4. *Cambiar tabla de Host*
Cuando selecciona la opción <4> podrá editar en la tabla del host.

```bash

Enter your choice [1-8] : 4
--------------------------------------------------------------------------------------------------------------------------
A continuacion podra editar en la tabla los host que necesite añadir
--------------------------------------------------------------------------------------------------------------------------
Cuando abra el archivo debera insertar al final  la IP y el nombre de la siguiente namera : [<192.168.137.30 k8s-master>] 
--------------------------------------------------------------------------------------------------------------------------
Para guadar los cambios debes <Ctrl + X> luego <Y> y <Enter>
--------------------------------------------------------------------------------------------------------------------------
Press [Enter] key to continue...

```

#### 5. *Agregar Permisos de Firewall*

Con la opción <5> aparecerá una lista de opciones de Firewall que le permitirá habilitar puertos, podrá ver el estado y demás, para cada una de las opciones se muestra un ejemplo cuando se ejecuta.
En primer lugar se ejecuta automáticamente *sudo apt install vsftpd* por si la máquina no lo tiene.

```bash 

-------------------------------------------------------
Si desea habilitar el Firewall escriba : FW1
-------------------------------------------------------
Si desea ver el estado del Firewall escriba : FW2
-------------------------------------------------------
Si desea habilitar puerto TCP escriba : FW3
-------------------------------------------------------
Si desea habilitar puerto UDP : FW4
-------------------------------------------------------
Si desea habilitar rango puerto TCP escriba : FW5
-------------------------------------------------------
Si desea habilitar rango puerto UDP escriba : FW6
-------------------------------------------------------
Si desea probar netstat escriba : FW7
-------------------------------------------------------
Si desea probar con curl escriba : FW8
-------------------------------------------------------

Digite la interfaz : FW5

Digite el rango de puertos TCP EJ: [<30000 32767>] : 30000 31000

----------------------------- Fin del Script ------------------------------------------
        
```
#### 6. *Editar DNS Server*

Al ejecutar la opción <6> se le listarán seis opciones en las cuales podrás activar, parar, conocer el estado, restaurar o editar el DNS, en la última opción te llevará a *nano /etc/resolv.conf* donde podrás editar, el resto de opciones de ejecutaran automáticamente después de ejecutar la opción.

```bash

-------------------------------------------------------
Si desea activar el DNS escriba : D1
-------------------------------------------------------
Si desea parar el DNS escriba : D2
-------------------------------------------------------
Si desea conocer el estado del DNS escriba : D3
-------------------------------------------------------
Si desea restaurar el DNS escriba : D4
-------------------------------------------------------
Si desea editar el DNS escriba EJ: [<nameserver 8.8.4.4>] : D5
-------------------------------------------------------
Digite la opción :  D5
    
```
Si escribe una opción diferente a las que se presentan ahí aparecerá: 

```bash
Error: Invalid option...
----------------------------- Fin del Script -----------------------------------------
Press [Enter] key to continue...

```

#### 7. *Configurar proxy*
Cuando desee ejecutar la opción <7> podrá modificar la tabla del proxy, en el archivo *nano .bashrc* se creó una sección en la parte infererior identificada por *## CONFIGURACION DEL PROXY ##* lo cuál indica que después de este comentario se encontrarán las variables *HTTP_PROXY*, *HTTPS_PROXY*, *FTP_PROXY*, *NO_PROXY* y al frente de ellas podrá escribir los parámetros como se muestran en el ejemplo.

```bash
Enter your choice [1-8] : 7
A continuacion podra modificar la tabla de proxy
Ubique la seccion ## CONFIGURACION DEL PROXY ## e inserte los parametros solicitados
- --------------------------------- ---------
 Ejemplo:
- --------------------------------- ---------
-  1. HTTP_PROXY=10..236.50.83:8080        
- --------------------------------- ---------
-  2. HTTPS_PROXY= 10..236.50.83:8080       
- --------------------------------- ---------
-  3. FTP_PROXY= 10..236.50.83:8080        -
- --------------------------------- ---------
-  4. NO_PROXY=localhost, 127.0.0.1,       -
- --------------------------------- ---------
Para guadar los cambios debes <Ctrl + X> luego <Y> y <Enter>
Press [Enter] key to continue...        

--------------------------------------------------------------------------------------
####################### CONFIGURACION DE PROXY ######################
        HTTP_PROXY=
        HTTPS_PROXY=
        FTP_PROXY=
        NO_PROXY= 
----------------------------- Fin del Script ------------------------------------------

```
#### 8. *Instalación de Docker*

Al ejecutar la opción <8> se realiza la instalación de Docker-ce, en primer lugar le pregunta si desea instalarlo, luego internamente hace la instalación de los prerrequisitos, muestra la versión que tiene el docker instalado, luego inicia docker con el sistema.


```bash
-----------------------------------------------------------------------------
Inicia instalacion docker CE
-----------------------------------------------------------------------------
>> Paso 1: Desea Instalar Docker (y/n)? y
-----------------------------------------------------------------------------
Instalación Prerequisitios
-----------------------------------------------------------------------------

-----------------------------------------------------------------------------
Verificar Version"
-----------------------------------------------------------------------------

        
```
Crea el usuario de Docker y agrega permisos de usuario de ubuntu al grupo de Docker, se crea el folder donde estarán las imágenes.
Luego hace la instalación de Docker-compose y muestra la versión. 

```bash
-----------------------------------------------------------------------------
Iniciar docker con el sistema
-----------------------------------------------------------------------------
               
-----------------------------------------------------------------------------
Crear usuario de Docker
-----------------------------------------------------------------------------

-----------------------------------------------------------------------------
Agregar permisos usuario ubunutu al grupo Docker
-----------------------------------------------------------------------------

-----------------------------------------------------------------------------
folder docker
-----------------------------------------------------------------------------
                    

Press [Enter] key to continue..." 

-----------------------------------------------------------------------------
Inicia instalacion Docker Compose                                            
-----------------------------------------------------------------------------

-----------------------------------------------------------------------------
Verificar docker-compose
-----------------------------------------------------------------------------
Press [Enter] key to continue... 

-----------------------------------------------------------------------------
Fin instalación Docker                                                       
-----------------------------------------------------------------------------
Press [Enter] key to continue...

```
Si no desea la instalación escriba *n* y le aparecerá:

```bash
-----------------------------------------------------------------------------
Sin Ajustes!!
-----------------------------------------------------------------------------

----------------- Fin del Script ----------------------------   
Press [Enter] key to continue...

```
Al ejecutar la opción *E* le aparecerá :
```bash
 Gracias!
```
Para finalizar, si ejecuta una opción que no se encuentra en el menú le aparecerá: 
```bash
Invalid option...	

```
