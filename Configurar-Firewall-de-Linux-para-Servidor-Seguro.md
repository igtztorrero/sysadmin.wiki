El Firewall de linux por defecto es el servicio iptables, a continuación veremos como configurarlo para nuestro servidor seguro.

#### Precauciones Previas:
Antes de empezar a trabajar con el firewall, es conveniente tomar 2 consideraciones importantes:
* Respaldar la configuracion actual del firewall
* Apagar el servicio iptables cada 10 minutos, por si definimos incorrectamente las reglas del firewall y nos quedamos sin poder entrar al servidor.

### Respaldar y Restaurar la configuracion del firewall
````
# El archivo de reglas del firewall es \etc\sysconfig\iptables y puede ser visualizado con:
cat \etc\sysconfig\iptables

# Si queremos ver la configuracion que tiene el firewall actualmente usamos:
iptables -L -v -n;

# Para respaldar en un archivo la configuracion del firewall usamos
iptables-save > /root/firewall.rules.20120731.txt

# Para apagar o desactivar el servicio de firewall usamos:
service iptables stop
iptables: Setting chains to policy ACCEPT: nat mangle filte[  OK  ]
iptables: Flushing firewall rules:                         [  OK  ]
iptables: Unloading modules:                               [  OK  ]

# Otra forma de apagar el servicio iptables es:
/etc/init.d/iptables stop
iptables: Setting chains to policy ACCEPT: nat mangle filte[  OK  ]
iptables: Flushing firewall rules:                         [  OK  ]
iptables: Unloading modules:                               [  OK  ]

# Una vez apagado el servicio podemos listar las reglas 
# veremos que no hay ninguna activa
# que TODAS las politicas son ACCEPT
iptables -L -v -n;
Chain INPUT (policy ACCEPT 59 packets, 4316 bytes)
pkts bytes target     prot opt in     out     source               destination         
Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
pkts bytes target     prot opt in     out     source               destination         
Chain OUTPUT (policy ACCEPT 29 packets, 3140 bytes)
pkts bytes target     prot opt in     out     source               destination         

# Para restablecer las reglas guardadas con anterioridad usamos:
# iptables-restore, que permite.
#  1) establecer las reglas indicadas en el archivo 
#  2) iniciar el servicio iptables
iptables-restore < /root/firewall.rules.20120731.txt 
````

### Apagar servicio iptables cada 10 minutos
Cuando estamos experimentando con las reglas del firewall en  un servidor remoto, es muy importante configurar el sistema, para que automaticamente apague el servicio de firewall cada 10 minutos, por si cometimos algun error en las reglas, que nos impida acceder nuevamente al servidor.

````
crontab -e
# Este linea apaga el firewall en los minutos 0,10,20,30,40 y 50 de cada hora
*/10 * * * * /etc/init.d/iptables stop > /dev/null
````
Es IMPORTANTE que una vez que hayamos terminado las pruebas del firewall comentariemos esa linea iniciandola con un # o la borremos de las tareas programadas.

### Configuración Básica de Firewall 
El siguiente script realiza la configuración básica del firewall (servicio iptables) para permitir:
* Acceso al servicio SSH mediante el puerto 22 y 17722
* Permitir SOLAMENTE 3 intentos de login al ssh, durante un periodo de 5 minutos
* Acceso al servicio de servidor web, mediante el puerto 80 y 443

Contenido del script /root/myfirewall.sh
```
#!/bin/bash

# Flush all chains
iptables -F
iptables -X

# Set Policies DROP for built-in (system) chains
iptables -P FORWARD DROP
iptables -P OUTPUT  DROP
iptables -P INPUT   DROP

# Define my SSH Chain
# Permit only 3 fail attempts to login into ssh, during a 5 minutes period
# every time the user try to login, start the 5 minutes period.
# We use module "recent" to create a list named: "sshlist"
# Create chain.
# Add connection to list: sshlist.
# Is 4th attempt in 5 minutes ? => Drop connection don't answer
# Accept connection
iptables -N sshchain
iptables -A sshchain -m recent --set    --name sshlist
iptables -A sshchain -m recent --update --name sshlist --seconds 300 --hitcount 4 -j DROP
iptables -A sshchain -j ACCEPT

# INPUT Chain
# Accept all from localhost. Accept connection from socket related or established
# If destination port is 22 or 17722 jumpt to sshchain
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -A INPUT -p TCP --dport 22    -m state --state NEW -j sshchain
iptables -A INPUT -p TCP --dport 17722 -m state --state NEW -j sshchain

# OUTPUT Chain
# Permit all trafic from localhost interfase
# Permit all trafic in socket with state ESTABLISHED on source port: 22,80,443,17722
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A OUTPUT -p tcp -m multiport --sports 22,17722,80,443 -m state --state ESTABLISHED -j ACCEPT

# Reset counters. Save iptable file. Restart service
iptables -Z
service iptables save
service iptables restart

```

### Ejecutar script que define el firewall
```
cd /root
chmod +x myfirewall.sh
./myfirewall.sh
iptables: Saving firewall rules to /etc/sysconfig/iptables:[  OK  ]
iptables: Setting chains to policy ACCEPT: nat mangle filte[  OK  ]
iptables: Flushing firewall rules:                         [  OK  ]
iptables: Unloading modules:                               [  OK  ]
iptables: Applying firewall rules:                         [  OK  ]

# Revisar nuevas configuracion
iptables -L -V -n
```

### Eliminar acceso al puerto default de ssh (22)
Una vez que hayamos probado el acceso al ssh, usando el nuevo puerto (17722) podemos cerrar el acceso a recibir conexiones por el puerto 22, comentariando la linea de la regla INPUT del puerto 22 y volviendo a ejecutar el script que define nuestro firewall.
```
vi /root/myfirewall.sh
#iptables -A INPUT -p TCP --dport 22    -m state --state NEW -j sshchain
/root/myfirewall.sh
```

### Referencias:
http://www.thegeekstuff.com/2011/06/iptables-rules-examples/
http://thiemonagel.de/2006/02/preventing-brute-force-attacks-using-iptables-recent-matching/
