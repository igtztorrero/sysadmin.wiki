### Instalar Nginx 
Como Nginx NO forma parte del repositorio de Centos, para instalarlo debemos crear configurar el acceso al repositorio de Nginx

```
vi /etc/yum.repos.d/nginx.repo
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1

yum install nginx

service nginx status
nginx is stopped

nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

service nginx start
Starting nginx:                                            [  OK  ]
```

### Autoinicio del servicio web nginx
Las nuevas versiones Nginx automaticamente se pone en autoinicio, podemos confirmarlo con
```
chkconfig --list nginx
nginx          	0:off	1:off	2:on	3:on	4:on	5:on	6:off

#En caso de que aparezca en off, podemos usar:
chkconfig nginx on
```
Otra herramienta que podemos usar para verificar los servicios de autoinicio es: ntsysv

### Probar el servicio WWW Nginx

Una vez iniciado el servicio web de Nginx, podemos probarlo usando curl.
```
curl http://localhost
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>
<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

Para probar en forma remota, desde el browser de tu PC escribe: http://50.30.47.221 (dirección IP de tu servidor) y se deberá mostrar la pantalla bienvenida de nginx.

> Si falla la consulta desde tu browser, seguramente tu firewall esta bloqueando el acceso. Revisar la configuracion del firewall del servidor con: iptables -L -v -n


###Configuracion de Nginx

Normalmente en Nginx tendras:
* Directorio de instalacion: /etc/nginx
* Archivo de configuracion: /etc/nginx/nginx.conf
* Directorio de configuracion de dominios: /etc/nginx/conf.d

Para probar la configuracion de Nginx
```
nginx -t
  nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Configurar algunas variables
```
vi /etc/nginx/nginx.conf

...
# set worker_processes based on your cpu cores or auto
worker_processes  auto;

http {
	# para nombres de dominio largos hasta 64 caracteres
	server_names_hash_bucket_size 64;

	# use sendfile() instead of read()+write()
	sendfile        on;
	    
	# send http head in one packet
	tcp_nopush     on;

	# timeout for keep-alive connections
	keepalive_timeout  120;

	# use compression
	gzip  on;

}
```


Configuracion de Dominios
-----
El directorio en donde se guarda la configuracion de los diferentes dominios es:
	/etc/nginx/conf.d
		default.conf	<--- Contiene las directivas por default para localhost
		examplessl.conf	<--- Es un ejemplo de como configurar SSL en el dominio

Todos los archivos contenidos en este directorio son cargados porque en el archivo de configuracion encuentras:
	include /etc/nginx/conf.d/*.conf;

Asi que la recomendación es crear un archivo con extension .conf para cada dominio de tu servidor

Hay muchos ejemplos de configuracion de NGinx en: http://wiki.nginx.org/Configuration



Crear archivo de configuracion para nuestro dominio
----
```
# Crear archivo cambiando midominio.com por el nombre de tu dominio
vi /etc/nginx/conf.d/midominio.com

# Redireccionar http://midominio.com a http://www.midominio.com
server{
    listen       80;
    server_name  midominio.com;
    return       301 http://www.midominio.com$request_uri;
}

# Definir midominio.com
server {
    listen       80;
    server_name  www.midominio.com;

    # Ubicacion de mi directorio root en /var/www
    location / {
        root   /var/www/midominio.com/;
        index  index.php index.html index.htm;
        try_files $uri $uri/ /index.php?$args;
    }

    # Archvios de error
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # PHP si lo usamos transferir petciones terminadas en .php 
    # al servidor fastcgi escuchando en 127.0.0.1:9000
    location ~ \.php$ {
        root           /var/www/midominio.com;
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

}
```

Crear directorio para nuestro dominio
---
```
	# Crear usuario para ftp, sin directorio en /home y sin acceso a ssh
	adduser -M -s /sbin/nologin midominiousr

	mkdir /var/www
	cd /var/www
	mkdir midominio.com
	chown midominiousr:nginx midominio.com
	cd midominio.com
	vi index.html
<!doctype html>
<html lang=en>
<head>
<meta charset=utf-8>
<title>Bienvenido</title>
</head>
<body>
<p>Bienvenido a MiDominio.com</p>
</body>
</html>
```


Probar el nuevo dominio
-----
```
service nginx restart
```
asegurarse el dns de tu dominio este apuntando a la direccion ip de tu servidor
en tu browser visitar: midominio.com y deberá salir nuestra pagina de bienvenida




Instalar PHP
-----
```
yum install php-fpm
chkconfig php-fpm on

vi /etc/php.ini
	...
	cgi.fix_pathinfo=0
	...
# Reconfigurar PHP-FPM para redefinir usuario y grupo de ejecucion de php en web
vi /etc/php-fpm/www.conf
	...
	user = nginx
	group = nginx
	...

#Iniciar servicio
service php-fpm start
Starting php-fpm:                                          [  OK  ]

#Verificar que estamos escuchando en el puerto 9000
netstat -natp
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address               Foreign Address             State       PID/Program name   
tcp        0      0 0.0.0.0:17722               0.0.0.0:*                   LISTEN      491/sshd            
tcp        0      0 127.0.0.1:9000              0.0.0.0:*                   LISTEN      22798/php-fpm       
tcp        0      0 0.0.0.0:80                  0.0.0.0:*                   LISTEN      21872/nginx         
tcp        0      0 :::17722                    :::*                        LISTEN      491/sshd   

# Crear archivo de prueba de php
cd /var/www/midominiocom
vi phpinfo.php
	<?php phpinfo(); ?>
Visitar http://dominio2.com/phpinfo.php se debera mostrar la pagina de phpinfo()

```

### Referencias
http://codecondo.com/wordpress-tutorials-digitalocean/
https://www.digitalocean.com/community/articles/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-6
https://www.digitalocean.com/community/articles/how-to-install-wordpress-with-nginx-on-centos-6--2
http://nginx.org/en/docs/ngx_core_module.html#worker_processes
http://www.codestance.com/tutorials-archive/nginx-tuning-for-best-performance-255
http://dak1n1.com/blog/12-nginx-performance-tuning