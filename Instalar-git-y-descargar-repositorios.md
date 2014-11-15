### Instalar git
`
yum install git
`
### Configurar git
```
git config --global user.name "My Name"
git config --global user.email "me@mail.org"

# Generar archivos llaves de ssh para nuestro servidor
ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): 
Created directory '/root/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
2b:49:f9:4d:aa:06:ae:68:d1:51:38:c2:89:c9:37:af root@midominio.com
The key's randomart image is:
+--[ RSA 2048]----+
|+.. .            |
|o= = .           |
|  o =            |
|   . . .         |
|  . o o S .      |
| . E.. o =       |
|  .. .o + .      |
| o  . .o         |
|o .. ..          |
+-----------------+

# Mostrar los archivos recien creados
ll ~/.ssh 
total 8
-rw------- 1 root root 1675 Nov 14 15:22 id_rsa
-rw-r--r-- 1 root root  407 Nov 14 15:22 id_rsa.pub


# Descargar llave publica, para insertarla en bitbucket o tu proveedor de git
cat ~/.ssh/id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEA1Mokjh882882khjkjhs90208290824cy48vp9pP62OEASoZbn3MJYdStLXm1hE1Sfibtih/FfCaTtvsK4L/WJ5nnPlTs4HqGy06P29F8KBwDnLzWUmfqYMfWDJj/uRQcjTAMOls8SEnPT9bWPmqqoWH9xW1rSky93ZoFNOtEFU3h8fDUE2pCViX5akI/nVLbTT6ftRtdFEH3ggzZ0v88fNGwf7Pa6QqOa/3/t9QEOx4BVNwZH2DMsAKr4VZLVw== 

```

###Instalar un repositorio
```
# Ir al directorio en donde instalaras el repositorio
cd /var/www/midominio.com
git clone git@bitbucket.org:username/projectname.git projdir/
Initialized empty Git repository in /var/www/midominio.com/projdir/.git/
The authenticity of host 'bitbucket.org (131.103.20.168)' can't be established.
RSA key fingerprint is 97:8c:1b:f2:6f:14:6b:5c:3b:ec:aa:4
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'bitbucket.org,131.103.20.168' (RSA) to the list of known hosts.
remote: Counting objects: 1049, done.
remote: Compressing objects: 100% (782/782), done.
remote: Total 1049 (delta 425), reused 713 (delta 241)
Receiving objects: 100% (1049/1049), 11.63 MiB | 9.97 MiB/s, done.
Resolving deltas: 100% (425/425), done.
```


###Consideraciones:
Si tenemos instalado el firewall para negar toda salida, debes agregar esta regla:
```
# Permit connection to port 22 for  git clon
iptables -A OUTPUT -p tcp --dport 22 -j ACCEPT
```
IMPORTANTE Proteger tus directorios .git para que el WebServer no los regrese
```
En Nginx usa la siguiente regla
    # Proteger directorios ocultos como .git
    location ~ /\.  { return 404; }
```