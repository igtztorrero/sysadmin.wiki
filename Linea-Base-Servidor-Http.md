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


### Actualizar Sistema Operativo
``` 
yum update
```


### Instalar Programas Básicos
```
yum install wget
yum install nano
```


