Como ya sabemos el programa SSH es la forma tradicional para administrar un servidor linux remoto. Por lo mismo es muy importante proteger el acceso a nuestro servidor, para impedir que personas no autorizadas puedan entrar.

La protección del acceso SSH se logra mediante:
* Impedir el acceso remoto al usuario root
* Cambiar el puerto default de ssh
* Configurar el firewall para permitir solo 3 intentos de login en 5 minutos

### Crear usuario para accesar SSH
Voy a crear un usuario nuevo, que será el que firmará via remota al servidor. Después voy a configurar el servicio sshd, para que no permita el acceso a root, y solo lo permita a mi usuario personal.

````
# Crear el usuario juanp
adduser juanp
passwd juanp
Changing password for user juanp.
New password: ********
Retype new password: *******
passwd: all authentication tokens updated successfully.

# Modificar el archivo de configuracion del servicio sshd, en las siguientes variables
# Port: Puerto a usar, poner 2 lineas. 22 y 17722. Posteriormente quitaremos el default 22
# Protocol: Version de protocolo. Usar la version 2, porque es la más segura
# MaxAuthTries: Intentos permitidos cuando se equivoca, antes de cerrar conex. Solo permitir 1
# LoginGraceTime: Tiempo en segundos para permitir teclear el password
# AllowUsers: Lista de nombres de usuario, separados por espacio que pueden firmarse.
vi /etc/ssh/sshd_config
Port 22
Port 17722
Protocol 2
MaxAuthTries 1
LoginGraceTime 30 
AllowUsers root juanp joseg

# Reiniciar servicio
service sshd restart
Stopping sshd:                                             [  OK  ]
Starting sshd:                                             [  OK  ]
````

### Probar acceso con usuario nuevo
A continuacion probaremos el acceso a nuestro servidor usando el nuevo usuario creado. Una vez adentro, cambiaremos de usuario a root, usando el comando "su" y por ultimo cerraremos sesión.
````
ssh jperez@50.30.33.27
jperez@50.30.33.27's password: *****
Last login: Fri Nov  7 14:36:18 2014 from 201.164.138.110
[jperez@usve ~]$ su -
Password: ***** <password de root>
[root@usve ~]# whoami
root
[root@usve ~]# exit
logout
[jperez@usve ~]$ exit
logout
Connection to 50.30.33.27 closed.
````

### Impedir acceso al root
Una vez que probamos el acceso a nuestro servidor con el usuario juanp, vamos a eliminar el acceso al usuario root, eliminandolo de la variable AllowUsers en el archivo de configuracion del sshd.
````
vi /etc/ssh/sshd_config
AllowUsers juanp joseg

# Reiniciar servicio
service sshd restart
Stopping sshd:                                             [  OK  ]
Starting sshd:                                             [  OK  ]

# Probar el acceso desde tu terminal usando el usuario root
ssh root@50.30.33.27
root@50.30.33.27's password: *****
Received disconnect from 50.30.33.27: 2: Too many authentication failures for root
````
Aun y cuando escribimos el password correcto, el acceso para el usuario root ha sido bloqueado.

