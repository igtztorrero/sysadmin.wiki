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

# Para respaldar en un archivo la configuracion del firewall usamos iptables-save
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

# Una vez apagado el servicio podemos listar las reglas y veremos que no hay ninguna activa.
# Veremos que TODAS las politicas son ACCEPT
iptables -L -v -n;
Chain INPUT (policy ACCEPT 59 packets, 4316 bytes)
pkts bytes target     prot opt in     out     source               destination         
Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
pkts bytes target     prot opt in     out     source               destination         
Chain OUTPUT (policy ACCEPT 29 packets, 3140 bytes)
pkts bytes target     prot opt in     out     source               destination         

# Para restablecer las reglas guardadas con anterioridad usamos:
iptables-restore < /root/firewall.rules.20120731.txt 

