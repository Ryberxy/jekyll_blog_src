---
title: Instalación de Wireshark y GNS3
description: Instalación de estas aplicaciones sobre Windows y Linux
author: Roberto Martín Rivera
categories: [Redes]
tags: [Windows, Linux, GNS3, Wireshark]
---

![Desktop View](/assets/img/post/wiresharkGNS3/images/image/image53.png){: width="972" height="589" }


![](images/image24.png)![](images/image17.png)![](images/image50.png)![](images/image24.png)

[1\. Instalación de wireshark en Debian 12](#h.89oiurra1bp)        [4](#h.89oiurra1bp)

[1.1 Introducción](#h.cab0sxmbn0zh)        [4](#h.cab0sxmbn0zh)

[1.2 Descarga del paquete](#h.uh0v5rpyrw2c)        [4](#h.uh0v5rpyrw2c)

[1.3 Funcionamiento de wireshark](#h.lqa7112utu4m)        [8](#h.lqa7112utu4m)

[2\. Instalación de GNS3 en Debian 12](#h.3guuhxby9h01)        [9](#h.3guuhxby9h01)

[2.1 Introducción](#h.8bqlvi6dplal)        [9](#h.8bqlvi6dplal)

[2.2 Descarga del paquete](#h.jhsq4g5v9wko)        [9](#h.jhsq4g5v9wko)

[3\. Instalación de GNS3 en Windows 10](#h.5m9wvtphjh3s)        [14](#h.5m9wvtphjh3s)

[3.1 Escenario de topología en GNS3](#h.5oqfcuk5gcgg)        [14](#h.5oqfcuk5gcgg)

[4\. Instalación de Wireshark en Windows 10](#h.8irgnsbchdvj)        [18](#h.8irgnsbchdvj)

[4.1 Funcionamiento y petición DHCP](#h.d3kal0pk11gm)        [21](#h.d3kal0pk11gm)

[5\. Bibliografía](#h.q6pnzhrbs5v7)        [22](#h.q6pnzhrbs5v7)

# 1\. Instalación de wireshark en Debian 12

## 1.1 Introducción

Wireshark es una herramienta analizadora de protocolos que captura y analiza paquetes de datos intercambiados a través de protocolo web, permite investigar y solucionar problemas con las comunicaciones y es compatible con un amplio margen de protocolos red, como lo son el TCP, UDP, HTTP, DNS, entre otros.

Proporciona una serie de utilidades y comandos de organización y filtrado de información que permiten analizar todo el tráfico que pasa por la red desde paquetes caídos y problemas de latencia hasta actividad maliciosa en la red.

Otras características de wireshark son la posibilidad de ver todo lo relacionado con los paquetes TCP stream pudiendo personalizar los filtros y no perder el flujo, decodificar cualquier paquete y exportarlos en formatos específicos para guardarlos, ver estadísticas de los paquetes capturados y reensamblar paquetes. Además cuenta con una herramienta llamada Tshark similar a la terminal de linux. Los comandos más destacados son rawshark, editcap, mergecap, text2pcap.

Los administradores de sistemas y de red hacen uso de esta herramienta para identificar dispositivos defectuosos que descartan paquetes, problemas de latencia, filtraciones de datos de una organización, incluso para intentos de piratería contra alguna organización.

Los requisitos mínimos para hacer uso de este software no son muy sofisticados, lo más importante es tener una tarjeta de red compatible para poder capturar, aunque hoy en día no es preocupación porque suelen venir integradas en los ordenadores.

## 1.2 Descarga del paquete

Lo primero que tenemos que hacer cuando vayamos a instalar un paquete es comprobar si el paquete está disponible para nuestro sistema operativo, para ello tenemos que dirigirnos a la página oficial de wireshark

![](images/image12.png)

Como podemos observar no hay ningún sistema operativo de unix, esto se debe a que GNU/Linux utiliza un sistema de empaquetado y tendríamos que ver si está el paquete de wireshark en los repositorios de nuestra distribución (Debian 12), de nuevo visitando la página oficial:

![](images/image43.png)

En este caso el paquete wireshark si está en los repositorios oficiales de Debian.

Cada vez que vayamos a instalar un paquete de los repositorios podemos utilizar el comando sudo apt policy nombre\_del\_paquete para saber qué versión está disponible en los repositorios de nuestro sistema operativo y si el paquete está instalado o no.

Una vez hecho esto, procedemos a introducir el siguiente comando para llevar a cabo la instalación:

![](images/image52.png)

Durante la instalación nos saldrá un cuadro que preguntará si los usuarios que no son superusuarios pueden realizar capturas, en mi caso señalaré que sí.

![](images/image16.png)

A continuación si abrimos la aplicación e intentamos realizar una captura nos devolverá permiso denegado porque no hemos dado permisos a nuestros usuarios sobre el archivo de la herramienta que realiza las capturas, dumpcap. Para ello ejecutaremos en la terminal el siguiente comando:  ![](images/image44.png)

El ‘+x’ se pone para dar el permiso a los usuarios de ejecutar la ruta del archivo que hemos indicado porque x significa execute en inglés.

## 1.3 Funcionamiento de wireshark

Abriremos el programa para ver que funciona de forma correcta y realizaremos una petición DNS:

Una petición DNS es una solicitud que se realiza a un servidor DNS( o servidor de nombres) que resuelve esta petición de dominio en una ip. En mi caso realizaré la captura de paquetes sobre la interfaz de red ethernet ens18 y haré una petición DNS a la página www.pccomponentes.com :

![](images/image41.png)

Como podemos observar he usado el filtro DNS para que solo me salgan paquetes con el protocolo DNS.

![](images/image32.png)

# 2\. Instalación de GNS3 en Debian 12

## 2.1 Introducción

GNS3 es un simulador de redes de computadoras de código abierto que permite a los usuarios diseñar, construir y simular redes combinando dispositivos tanto reales como virtuales.

Los requerimientos recomendados para usar esta herramienta son:

*   Sistema operativo: Windows 7 (64 bit) o superior
*   Procesador: 4 o más núcleos (aunque con 2 núcleos se puede tirar)
*   virtualización: Se requieren extensiones de virtualización. Es posible que deba habilitar esto a través del BIOS de su computadora.
*   Espacio en disco: Se recomienda 35 GB disponibles, pero 2 GB también se permiten para almacenar el programa y las imágenes
*   Notas adicionales: La virtualización de dispositivos consume mucho procesador y memoria, por tanto es clave tener en cuenta si el dispositivo configurado correctamente supera la RAM y la potencia de procesamiento.

Para que GNS3 funcione correctamente y pueda completar las simulaciones requiere de estos paquetes:

*   GNS3 GUI: Es la interfaz gráfica que permite diseñar y simular redes.
*   Wireshark
*   QEMU: Es un emulador y virtualizador que permite ejecutar sistemas operativos en las VM.
*   Python: Es el lenguaje de programación que se utiliza en la mayoría de scripts y herramientas en GNS3.

## 2.2 Descarga del paquete

Antes de descargar el paquete comprobaremos si nuestro sistema está actualizado, entonces haremos un apt update y si hay paquetes desactualizados haremos un apt upgrade.

Una vez hecho esto instalaremos todos los paquetes de los que depende GNS3:

![](images/image7.png)

A continuación describiré para que sirve cada paquete instalado:

|     |     |
| --- | --- |
| PAQUETE | FUNCIÓN |
| python3 | Lenguaje de programación utilizado para hacer scripts y desarrollar aplicaciones y páginas web |
| python3-pip | Gestor de paquetes para python3 que permite instalar y gestionar bibliotecas de python |
| python3-pyqt5 | Bindings de python para la biblioteca Qt5, que sirve para crear interfaces gráficas |
| python3-pyqt5.qtwebsockets | Soporte para Websockets en aplicaciones PyQt |
| python3-pyqt5.qtsvg | Permite usar archivos SVG en aplicaciones PyQt |
| qemu-kvm | QEMU más el hipervisor KVM para la virtualización de máquinas |
| qemu-utils | Utilidades de QEMU que sirve para gestionar las imágenes de disco y otras operaciones relacionadas con QEMU |
| docker-ce | Es el motor de contenedores |
| docker-ce-cli | Es la herramienta de línea de comandos para interactuar con Docker |
| containerd.io | Es el componente que gestiona la ejecución de los contenedores |
| docker-buildx-plugin | Mejora las capacidades de construcción de imágenes |
| docker-compose-plugin | Facilita la gestión de aplicaciones que usan múltiples contenedores |
| libvirt-clients | Herramienta de línea de comandos para interactuar con libvirt, que gestiona la virtualización |
| libvirt-daemon-system | Gestiona la virtualización a nivel de sistema |
| virtinst | Herramientas para crear y gestionar instancias de máquinas virtuales mediante libvirt |
| software-properties-common | Herramientas para gestionar repositorios de software de Debian, Ubuntu y derivados |
| ca-certificates | Certificaciones de autoridades de certificación para conexiones HTTPS |
| curl | Herramienta de línea de comandos para transferir datos con URL |
| gnupg2 | Es una herramienta de cifrado y firmas digitales, que utiliza OpenpGP |

### 2.2.1 DYNAMIPS

Al intentar instalar dynamips puede que el paquete no esté disponible en los repositorios actuales, por ello vamos a compilar el código fuente desde github.

1.  Buscamos el repositorio del paquete en github y lo clonamos:

![](images/image31.png)

2.  Accedemos al repositorio clonado y preparamos el entorno de compilación para mantener limpio el codigo fuente.

![](images/image23.png)

Salta el siguiente error:

![](images/image25.png)

Al parecer tenemos que instalar el paquete LibElf que es una librería dependencia de Dynamips.

![](images/image11.png)

3.  Volvemos a ejecutar cmake .. en /dynamips/build

4.  Ahora lanzamos el comando make para compilar dynamips

![](images/image8.png)

5.  Por último lo instalamos en la carpeta de binarios de nuestro sistema.

![](images/image34.png)

Comprobamos que está instalado:

![](images/image33.png)

Una vez hemos instalado todas las dependencias de GNS3, instalaremos haciendo uso de pipx el servidor de GNS3 y la interfaz gráfica:

pipx install gns3-server

pipx install gns3-gui

Tendremos que configurar la variable de entorno en el .bashrc para que estos programas puedan ser ejecutados.

![](images/image4.png)

![](images/image26.png)![](images/image26.png)

2.2.2 UBRIDGE

Clonamos el repositorio deb y hacemos make y después realizaremos las siguientes ordenes para dar permisos de ejecucion sobre el binario y permitir realizar capturas de red y enviar paquetes brutos.

Puede que nos de error porque no tenemos instalada la libreria libpcap-dev

hacemos sudo make install

![](images/image35.png)

2.2.3 VPCS

Ahora descargamos la versión de vpcs más nueva, y entramos en el directorio, luego a src y ejecutaremos un script que creará el binario vpcs, este lo reemplazaremos por el antiguo que está en /usr/bin

![](images/image1.png)

![](images/image9.png)

![](images/image37.png)

Ahora instalaremos aparte qemu, qemu-kvm y qemu-utils porque antes no pude instalarlos debido a un error en los repositorios de que no se encuentran los paquetes.

Para ello tenemos que ejecutar el comando sudo nano /etc/apt/sources.list y añadir los backports para poder instalar paquetes que no están en nuestros repositorios y con versiones más recientes sin necesidad de actualizar nuestra distribución entera a la versión más nueva.

![](images/image38.png)

Después de hacer esto haremos un sudo apt update para actualizar los repositorios y si queda algún paquete desactualizado ejecutaremos sudo apt upgrade.

A continuación ejecutaremos el comando:  ![](images/image30.png)

Y ahora sí debe instalarse.

Después instalaremos Docker de forma individual al igual que QEMU, ejecutaremos en la terminal el siguiente for para evitar conflictos con los paquetes que vamos a instalar :

for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done

A continuación añadiremos la clave GPG oficial de Docker para poder instalar su certificación, y posteriormente descargar los paquetes de Docker:

sudo apt-get update

sudo apt-get install ca-certificates curl(Este paquete os lo podéis ahorrar si habéis seguido paso a paso mi instalación)

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

Ahora añadimos el repositorio de Docker en las Apt sources:

echo \\

  "deb \[arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc\] https://download.docker.com/linux/debian \\

  $(. /etc/os-release && echo "$VERSION\_CODENAME") stable" | \\

sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

Finalmente instalaremos los paquetes de Docker:

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Para comprobar que funciona realizaremos la siguiente prueba:

![](images/image15.png)

Por último instalaremos GNS3 a partir de los siguientes comandos:

sudo add-apt-repository ppa:gns3/ppa

sudo apt install gns3-server gns3-gui

Al ejecutar estos comandos puede que os salga un error de que no se localizan los paquetes de gns3, he investigado otras formas de instalarlo y he llegado a la conclusión que es posible que este fallo se deba al haber instalado paquetes con pip, es un fallo que suele aparecer en python.

Entonces para arreglarlo vamos a crear un entorno virtual con venv al que llamaré env, aquí podemos instalar paquetes sin que afecten al sistema.

Para hacerlo ejecutamos los siguientes comandos:

Creamos el entorno virtual: python3 -m venv env

Lo activamos: source env/bin/activate

Instalamos el siguiente paquete: sudo apt install -y software-properties-common

Ahora instalaremos el GNS3 en nuestro entorno virtual:

pip install pyqt5

pip install gns3-server

pip install gns3-gui

Una vez ejecutados los comandos, si queremos saber qué versión se ha instalado u otros datos adicionales de los paquetes de GNS3 que hemos instalado y si se ha instalado correctamente, utilizaremos el siguiente comando en nuestro entorno virtual: pip3 show gns3-server gns3-gui

![](images/image28.png)

Activar GNS3: source nuestro\_entorno/bin/activate

iniciar GNS3: gns3

Para desactivar nuestro entorno virtual: deactivate

# 3\. Instalación de GNS3 en Windows 10

Si vamos a la página oficial de GNS3 nos pedirá registrarnos para descargar el archivo para Windows, entonces yo lo he instalado de la siguiente página web: [Lanzamientos · GNS3/gns3-gui](https://www.google.com/url?q=https://github.com/GNS3/gns3-gui/releases&sa=D&source=editors&ust=1760471864420595&usg=AOvVaw2AX5gBt2JOrpQnEUvePKON) .

Abriremos el archivo.exe que hemos instalado y comenzará la instalación, en el menú de instalación también nos da la opción a instalar VM GNS3(virtualbox) y Web Client, yo instalaré ambos.

Para seguir con la instalación de GNS3 nos pedirá que descarguemos también Npcap(v-1.78).

Cuando termine la instalación nos ofrecerá descargar SolarWinds, que consiste en un conjunto de herramientas para supervisar el rendimiento de redes, servidores y aplicaciones. En mi caso, no la instalaré de momento porque es una herramienta para entornos más complejos y a gran escala.

Una vez instalado tendremos por otra parte la interfaz de usuario de GNS3 WebClient.

## 3.1 Escenario de topología en GNS3

Cuando iniciemos GNS3 nos preguntará dónde vamos a correr las aplicaciones, y le diremos que localmente en nuestro computador:

![](images/image5.png)

Ahora indicaremos la ruta del servidor, el host y el puerto que se utilizará:

![](images/image54.png)

Si todo va correctamente nos saldrá este mensaje:

![](images/image51.png)

A continuación crearemos nuestro primer proyecto haciendo click sobre file en la esquina superior izquierda:

![](images/image39.png)

Comenzaremos con la topología, en este caso realizaré un escenario sobre 2 máquinas VPCS conectadas a un mismo switch y que hagan ping entre ellas.

En la parte izquierda observamos un menú que nos permite arrastrar a nuestro proyecto cualquier componente que nos haga falta para nuestro escenario y en la parte superior disponemos de una barra de herramientas, donde el botón verde (reproducir) encenderá todos los dispositivos en la topología, el botón amarillo (pausar) los suspenderá y el botón rojo (detener) apagará todos los dispositivos en nuestro escenario. Hay otro botón ( un cuadrado con letras) que nos permite mostrar la interfaz a la cual hemos conectado los dispositivos:

![](images/image27.png)

![](images/image19.png)![](images/image2.png)

Cuando pulsemos el botón de reproducir observaremos como los dispositivos pasan de color rojo a verde tanto en el escenario como en el sumario o tabla de contenidos.

A continuación, en la barra de herramientas le daremos al botón de abrir terminal en todos nuestros VPCS:

![](images/image55.png)

Por último configuraremos las tarjetas de red de nuestras máquinas VPCS, para ello tenemos que irnos a la terminal de la VPC 1 e introducir el siguiente comando:

![](images/image47.png)

192.168.1.2 es la ip que he asignado a la VPC 1, 255.255.255.0 es la máscara de red de esta ip.

Para la VPC 2 la ip tiene que ser diferente:

![](images/image21.png)

Ya tenemos configuradas las IPs de las máquinas ahora podemos hacer ping entre ellas de la siguiente forma:

VPC 1

![](images/image18.png)

VPC2

![](images/image20.png)

## 3.2 Instalación de GNS3 VM en Windows 10

En primer lugar entramos en la pagina oficial de gns3 que contiene GNS3 VM e instalamos VMware workstation and fusion:

![](images/image22.png)

Ahora crearemos una carpeta para GNS3 VM y extraeremos ahí el archivo.zip que acabamos de descargar, nos quedará un archivo ova que no podremos abrirlo sin un software de virtualización, yo en mi caso he instalado VMware Workstation 17 (podéis instalarlo en la página oficial, [VMware Workstation Pro: Now Available Free for Personal Use - VMware Workstation Zealot](https://www.google.com/url?q=https://blogs.vmware.com/workstation/2024/05/vmware-workstation-pro-now-available-free-for-personal-use.html&sa=D&source=editors&ust=1760471864434165&usg=AOvVaw3xn-tpsr051NB9oDTiVVRZ)). Os tiene que quedar un archivo así en la carpeta:

![](images/image46.png)

Ahora lo abriremos y nos preguntará para que lo usaremos, marcamos uso personal, si es así:

![](images/image10.png)

Continuamos y le ponemos un nombre a la máquina virtual:

![](images/image3.png)

Cuando la importemos nos saldrá una serie de comandos con su función, que podremos utilizar en la VM.

![](images/image49.png)

A continuación abrimos GNS3 y nos vamos a edit, preferences y en GNS3 VM señalamos activar GNS3 VM y le damos a refrescar, aplicamos y guardamos

![](images/image42.png)

Después de hacer esto veremos que la VM ya nos aparece en el sumario:

![](images/image6.png)

Por último abriremos VMware Workstation 17 y podremos modificar todo lo que queramos de nuestra máquina virtual, incluso crear más:

![](images/image29.png)

# 4\. Instalación de Wireshark en Windows 10

Nos dirigimos a la página oficial de wireshark y descargamos el archivo de la versión que necesitemos y que sea para windows. Ahora abrimos nuestro gestor de archivos e iniciamos el archivo de wireshark.exe:

![](images/image45.png)

Si queremos instalar alguna herramienta externa de captura la marcamos en este recuadro, yo marcaré Sshdump, Ciscodump y Wifidump para realizar capturas remotas a través de ssh.

A continuación podemos instalar el programa npcap v1.79, yo en mi caso tengo instalada la v1.78 porque me lo pedía GNS3, entonces no instalamos nada:

![](images/image56.png)

Ahora nos dirá que si queremos instalar USBPcap, lo instalamos para poder capturar el tráfico USB:

![](images/image13.png)

Ahora nos saldrá un cuadro que nos dice que reiniciemos, nos da dos opciones, yo lo haré manualmente para cerrar cualquier programa que tenga abierto y reiniciar, además es recomendable que después de instalar cualquier programa o aplicación reiniciéis vuestro computador para que se realicen los cambios producidos de forma correcta.

![](images/image40.png)

## 4.1 Funcionamiento y petición DHCP

Antes de nada debemos saber que el servidor DHCP asigna IPs, máscaras de red, la puerta de enlace y los servidores DNS que hayamos configurado a los ordenadores de una red.

Una petición DHCP se produce cuando un dispositivo solicita una dirección IP dentro de la red en la que está conectado ya sea por cable ethernet o por conexión inalámbrica y si hay un servidor DHCP dentro de la red automáticamente le asignará la ip ( y las máscaras de red, puerta de enlace, servidor DNS) a dicho dispositivo automáticamente. Además el puerto que suele utilizar el protocolo DHCP es el puerto UDP 67.

La captura de paquetes la realizaremos sobre la interfaz de red Ethernet:

![](images/image14.png)

Ahora buscamos cmd en la barra de Windows y abrimos una terminal, ejecutaremos el siguiente comando: ipconfig /renew

A continuación podemos observar filtrando el puerto 67 o 68 (los puertos que usa el protocolo DHCP) así, udp.port == 67![](images/image36.png)

![](images/image48.png)

# 5\. Bibliografía

[https://docs.gns3.com/docs/](https://www.google.com/url?q=https://docs.gns3.com/docs/&sa=D&source=editors&ust=1760471864448726&usg=AOvVaw2W3uNaj-UCSO_McU8O90eC)

[https://www.wireshark.org/](https://www.google.com/url?q=https://www.wireshark.org/&sa=D&source=editors&ust=1760471864448999&usg=AOvVaw1ih-h42wGvqL3yn0R3ZhQ2)

[https://github.com/GNS3/gns3-gui/releases](https://www.google.com/url?q=https://github.com/GNS3/gns3-gui/releases&sa=D&source=editors&ust=1760471864449301&usg=AOvVaw2zZLhT3TWoqnUTiZSWt9Bd)

[https://superuser.com/questions/1788720/how-to-install-gns3-on-debian12](https://www.google.com/url?q=https://superuser.com/questions/1788720/how-to-install-gns3-on-debian12&sa=D&source=editors&ust=1760471864449849&usg=AOvVaw1WyRhFUOLXS_7zqxo6tPqd)

[https://www.bing.com/videos/riverview/relatedvideo?&q=que+es+un+servidor+dhcp&&mid=32CDAA0F57D87D4420F332CDAA0F57D87D4420F3&&FORM=VRDGAR](https://www.google.com/url?q=https://www.bing.com/videos/riverview/relatedvideo?%26q%3Dque%2Bes%2Bun%2Bservidor%2Bdhcp%26%26mid%3D32CDAA0F57D87D4420F332CDAA0F57D87D4420F3%26%26FORM%3DVRDGAR&sa=D&source=editors&ust=1760471864450558&usg=AOvVaw1Bj-Ylqtvz65tNVoRmu_7X)

[https://www.redeszone.net/tutoriales/internet/que-es-protocolo-dhcp/](https://www.google.com/url?q=https://www.redeszone.net/tutoriales/internet/que-es-protocolo-dhcp/&sa=D&source=editors&ust=1760471864450984&usg=AOvVaw3cxf15edvIbVPNRvSkVAta)

[https://www.cloudflare.com/es-es/learning/dns/what-is-dns/](https://www.google.com/url?q=https://www.cloudflare.com/es-es/learning/dns/what-is-dns/&sa=D&source=editors&ust=1760471864451385&usg=AOvVaw3RqcWlid2aLnKlY7sxpcyk)

[https://docs.docker.com/engine/install/debian/](https://www.google.com/url?q=https://docs.docker.com/engine/install/debian/&sa=D&source=editors&ust=1760471864451737&usg=AOvVaw3kj40X6-7Os0S-ai2rMiL8)
