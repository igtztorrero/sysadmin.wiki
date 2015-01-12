En este documento encontrarás las indicaciones necesarias para crear tu servidor web http, en el que se pueden instalar algunas otras aplicaciones.

Las carácteristicas a instalar son:
* Sistema Operativo: Linux Centos
* Servidor de Aplicaciones: Nginx
* Manejador de Base de datos: MariaDb
* Lenguaje para aplicaciones: Php

### Cambiar Zona Horaria
```
cd /etc
mv localtime localtime.bak
ln -sf /usr/share/zoneinfo/America/Monterrey localtime
```

### Historial Ilimitado de Comandos
Con el objetivo de tener un historial de todos los comandos que se han ejecutado en nuestro servidor, configuraremos el **Historial Ilimitado de Comandos**

Agregar estas lineas al  archivo ~/.bash_profile
```
vi ~/.bash_profile

# Historial ilimitado de comandos
export HISTFILESIZE=
export HISTSIZE=
export HISTTIMEFORMAT="[%F %T] "

```

El historial de comandos se guarda por default en: ~/.bash_history
Lo puedes consultar con el comando: history | less


### Definir Nombre del Servidor
```
vi /etc/sysconfig/network
HOSTNAME="midominio.com"

vi /etc/hosts
127.0.0.1 midominio.com
myip.99.99.99 midomino.com

# ejecutar hostname
hostname midominio.com

# reiniciar servidor
shutdown now -r

```

### Cambiar Servidor de Nombres de Dominio
``` 
vi /etc/resolv.conf
# Poner los servidores de Google, si es que no confias en tu proveedor
nameserver 8.8.8.8
nameserver 8.8.4.4

# Idenfificar el nombre de nuestro adaptador normalmente: eth0, venet0
ifconfig

# Editar archivo de configuracion de adaptador de red
vi /etc/sysconfig/network-scripts/ifcfg-eth0
# No modificar el archivo /etc/resolv.conf
PEERDNS=no
``` 

### Actualizar Sistema Operativo
``` 
yum update
```

### Instalar Programas Básicos
```
yum install wget
yum install nano
```

### Mantener a tiempo el servidor
Si estas usando un VPS seguramente la fecha y hora de tu servidor, estará correctos, además no podras cambiar la fecha ni hora, ya que dependen del reloj del contenedor de servidores. Por tanto no ocupas realizar estos pasos. Para mantener a tiempo nuestro servidor usamos el servicio NTP
```
#Instalar servicio
yum install ntp
#Configurar servicio para autoiniciar --> chkconfig --levels 235 ntpd on
chkconfig ntpd on	
#Configurar servidor a usar como fuente de tiempo
ntpdate pool.ntp.org		Synchronize the system clock with 0.pool.ntp.org server:
#Iniciar servicio
service ntpd start
```

