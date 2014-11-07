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

