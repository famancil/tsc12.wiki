### Issue #1 Red Pública y seguridad
***
1. Se habilita el servicio de “Network Manager” mediante “systemctl enable NetworkManager”. Y como hace conflicto con el servicio de network, se desabilita mediante “systemctl disable network”.
2. Se inicia el servicio “systemctl start NetworkManager”.
3. Se modifica el peso de eth0, el cual trabajando con NetworkManager (usando el terminal nmcli), es 600. Usando el comando “nmcli connection modify eth0  ipv4.route-metric 600” y activando la conexión mediante “nmcli connection up eth0”.
4. Se añade una conexión para la red publica mediante “nmcli con add con-name public ifname eth1 autoconnect yes type ethernet ip4 204.87.169.125/26 gw4 204.87.169.65”. 
5. Se sube la conexión mediante “nmcli connection up public”.
6. Para configurar en IPV6 se usa el comando “nmcli connection modify public ipv6.addresses 2800:270:c:6::125/64 ipv6.gateway 2800:270:c:6::1”. 
7. Finalmente, se cambia la interfaz “eth1” (con la conexión publica) a la zona publica, mediante 
“firewall-cmd --permanent --zone=public --change-interface=eth1” y “nmcli con mod public connection.zone public”. Y para la interfaz “eth0” se pone en la red privada “internal” usando “firewall-cmd --permanent --zone=internal --change-interface=eth0”. Y para prevenir que no se deshagan los cambios en un reinicio, se usa el comando “firewall-cmd --reload”.

### Issue #2 Instalación de PHP-FPM
***
1. Se instala el repositorio "ius" mediante el script encontrado en la pagina (link: https://setup.ius.io/), guardando en un archivo "install.sh" (en el directorio de famancil y fdasilva) y ejecutándolo mediante "./install.sh". 
2. Se instala la versión 7.1 de PHP, mediante el comando "yum install php71u-fpm*" el cual no solo instalara el paquete php-fpm, sino que tambien la configuración para nginx y apache (se usara nginx en el siguiente issue).
3. Por temas de seguridad, en el archivo "php.ini" se cambia el valor de "cgi.fix_pathinfo" de 1 a 0, esto es para que no se ejecuten script PHP malicioso.
4. En el archivo "www.conf" del directorio /etc/php-fpm.d, se habilita la variable "listen", la cual puede escuchar "Unix Socket" y conexión mediante "TCP/IP". Unix Socket son los procesos que comunican entre socket's de tipo unix de una misma maquina, en cambio para TCP/IP se comunican mediante socket's con una ip especifica y un puerto especifico. Como los procesos de php-fpm seran dentro de la misma maquina, se escuchara por "unix socket", así serán más rápida la comunicación que TCP/IP. 
5. Para usuario y grupo, serán quienes ocupen los procesos php-fpm, los cuales seran nginx. Por lo tanto, se cambia el nombre del usuario y group por nginx.
6. Para el manejo de procesos (Process Management), existen variables importante como "pm.max_children" (Cantidad de máxima de procesos que correra php-fpm. Se seteara el numero en pm modo "static" y sera el máximo que creara en modo dynamic, dependiendo de la cantidad de nucleos que tenga el CPU sera la cantidad de procesos), "pm.start_servers" (Cantidad inicial de procesos que corre php-fpm), "pm.min_spare_servers" (Cantidad de procesos que estan en modo "stand-by" o libres para request. Usado cuando pm esta en modo "dynamic", ayuda tener algunos procesos libres para request cuando el servidor se demora en algunas consultas), "pm.max_spare_servers" (Cantidad de procesos maximos que estaran disponible, usado solo con pm modo "dynamic", el mismo argumento para pm.max_spare_servers) y "pm.max_requests" (Cantidad máxima de consultas que recibe un proceso php-fpm, ayuda para hacer mas rapido el flujo entre procesos). 
7. Slowlog, es una variable que se setea en el archivo "www.conf" para manejar consultas que superan un tiempo aceptable de resolución de una consulta. Al setear esta variable se guardaran los logs de la consulta en el archivo slow.log, el cual al revisarlo se puede tener mas información de que porque se demora mucho tiempo, ademas se puede setear el timeout (request_slowlog_timeout) para llevarlo al archivo mencionado.
8. Se habilita el servicio php-fpm mediante "systemctl enable php-fpm" y se inicia con "systemctl start php-fpm".

### Issue #3 Configuración de serverblock de nginx
***
1. En el archivo "server.conf" dentro del directorio /etc/nginx/conf.d, se sobreescribe el DocumentRoot a "/srv/www/opencart".
2. Para los archivos con extensión ".php", que esten dentro del DocumentRoot, se ejecutaran en el "location ~ \.php$" (usando expresión regular para coincidir con los archivos php).
3. De la misma forma que hicimos un proxy_pass a un servicio, para el servicio php-fpm usamos "fastcgi_pass unix:/run/php-fpm/www.sock" para pasar desde nginx al servicio php-fpm, y para esto es necesario cambiar los permisos para leer "www.sock" usando "chown -R nginx:nginx /run/php-fpm/www.sock" (dejando nginx como dueño).
4. Se setean algunos variables de php-fpm para mejorar la comunicación entre nginx y php-fpm (se incluyen los parametros de fastcgi mediante "include fastcgi_params").
5. Finalmente se reinicia los dos servicios "systemctl restart nginx" y "systemctl restart php-fpm".
### Issue #4 Instalación de Percona Server
***
1. Instalamos el repositorio del servidor de base de datos Percona con el comando: yum install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm
2. Vemos si hay paquetes que coincidan con percona: yum list | grep percona
3. Luego instalamos la que encontramos: yum install Percona-Server-server-57
4. Verificamos el archivo que se nos creo y vemos que password fue generada por defecto, para ello utilizamos: cat /var/log/mysqld.log |grep generated. 
5. Seteamos la password para root: sudo mysql_secure_installation.
6. Luego debemos crear una base de datos y un usuario dueño de ella. Entramos a mysql con: mysql -u root -p
7. Una vez dentro, creamos la BD con: “CREATE DATABASE opencart;” y el usuario con: “CREATE USER 'openCartUser'@'localhost' IDENTIFIED BY '*******' al cual le asignamos una password también.
8. Luego le damos los permisos necesarios al usuario: GRANT ALL PRIVILEGES ON opencart.* TO  'openCartUser'@'localhost';
9. Finalmente refrescamos los privilegios dados: "FLUSH PRIVILEGES;”

### Issue #5 Instalación OpenCart
***
1. Lo primero fue clonar el repositorio que se encontraba en git: https://github.com/opencart/opencart.git
2. Luego en la carpeta opencart creada, cambiamos el nombre del archivo config-dist.php a config.php que esta en la carpeta upload : _cp upload/config-dist.php upload/config.php_
3. Hacemos el paso dos,es decir cambiar el nombre de config-dist.php a config.php pero estos estan en la carpeta admin: cp upload/admin/config-dist.php upload/admin/config.php
4. Utilizamos el comando: shopt -s dotglob, para poder copiar también los archivos ocultos que trae upload.
5. Movemos los archivos de upload al directorio opencart: mv upload/* . Y eliminamos el directorio: rm -rf upload
6. Luego cambiamos el dueño de opencart, para que sea nginx el que lo maneje: sudo chown -R nginx:nginx opencart/
7. Por seguridad, configuramos los permisos para que solo nginx puede tener acceso: sudo chmod -R 750 opencart/
8. Al reiniciar el servicio de nginx, se puede observar un conflicto con SELinux (permiso denegado de lectura y escritura). El cual se soluciona cambiando el contexto de seguridad a "httpd_sys_content_rw_t" mediante el comando "chcon -R -t httpd_sys_content_rw_t /srv/www/opencart/".
9. Se instalan algunas extensiones de PHP pedidas como "JSON","GD" y "MYSQL". Se instalan mediante el comando "yum install php71u-json php71u-gd php71u-mysqlnd".
10. Finalmente, a traves del dominio de "grupo07.mosorio.me" se procede a instalar OpenCart, seteando la base de datos y usuario de mysql creados en la issue anterior.
### Issue #6 Nueva máquina
***
1. Partimos con la configuración de OpenSSH, es decir entramos a via vim a: /etc/ssh/sshd_config dentro del archivo, cambiamos lo siguiente: PasswordAuthentication yes a no y PubkeyAuthentication no a yes.
2. Guardaramos las llaves ssh del archivo authorized_keys de la primera máquina en la segunda maquina.Para poder tener acceso desde nuestros computadores.Para guardar los cambios aplicamos el comando: systemctl restart sshd.
3.Seguimos con la configuración de múltiples discos. Aplicamos el comando lsblk para ver los discos. Formateamos el dispositivo /dev/sdb a xfs. Igual que en la primera máquina lo montamos en /srv: mount /dev/sdb /srv
4. Entramos al archivo: vim /etc/fstab y agregamos la linea /dev/sdb /srv xfs defaults 0 0. Donde indicamos, el lugar de disco a montar, el lugar donde se montara, el tipo de filesystem y otras opciones. Finalmente para testear desmontamos el disco: umount /dev/sdb y probamos el montaje automático con: mount -a.
5. Luego seguimos con Seguridad Mandatory Access Control. Primero instalamos las herramientas de SElinux: yum install setroubleshoot setools. Probamos si funciona con: sealert -a /var/log/audit/audit.log
6. Para la comunicación interna de los servidores cambiamos la eth0 de la zona public a la internal para mayor seguridad (en ambas máquinas). Luego debemos agregar el puerto requerido para la comunicación, esto lo hacemos con: firewall-cmd --permanent --zone=internal --add-port:3306/tcp para ambas también. Y finalmente confirmamos los cambios con: firewall-cmd --reload (en ambas).

### Issue #7 Reparando la configuración anterior
***
1. "worker_processes": Es la cantidad de procesos que trabaja en nginx, en si un “worker_processes” se representa como un nucleo del CPU. Por ahora solo tiene 1 por ende está bien que en archivo de configuración "nginx.conf" este seteado como auto.
2. "worker_connections": Es la cantidad de conexiones simultaneadas que puede tener un “worker_processes”, para esta maquina es 1024 (este valor es entregado por el comando "ulimit -n"). En el archivo de configuración "nginx.conf" se encuentra ya seteado.
3. "server_tokens": Sirve para mostrar la versión de nginx en las cabezeras. Por temas de seguridad se setea en el archivo de configuración como “off”.
4. "listen": Es para escuchar las IP's y/o puertos que lleguen al servidor nginx. Para este caso se escucha para el puerto 80 para http, 443 para https en el serverblock de "server.conf" del directorio nginx/conf.d.
5. Configuración de logs por separado: Dentro del archivo nginx.conf, ponemos donde queremos que esten los logs de acceso y error usando el estándar /var/log/nginx/{$host}.access.log ($host representa el valor de "server_name", el nombre del dominio). De esta manera se diferenciaran los logs por el dominio que tengan.

### Issue #8 TLS
***
1. Se instala el generador de certificados TLS "Certbot" aprobado por la autoridad de la pagina "Let's Encript". Para esto es necesario tener habilitado el repositorio de epel. Para instalar Certbot, se usa el comando "yum install certbot-nginx".
2. Para comenzar se aplica "certbot --nginx", el cual se elige de todos los serverblock's, el dominio al cual se le generara el certificado TLS. Se puede observar que Certbot genero dos serverblock's, uno para escuchar en el puerto 80 (http), el cual redirige al https, que es el otro serverblock que escucha en el puerto 443.
3. Una vez generado el certificado y el codigo para usarlo en el serverblock del dominio elegido, usando "Mozilla SSL Configuration Generator" para agregar variables importantes como la versión del TLS (1.2), las claves para cifrar, entre otras más. 
4. La variable "ssl_protocols" refleja la versión del certificado TLS, el cual esta en versión 1.2 que es la actual.
5. Se añade en el "listen" de cada serverblock, la etiqueta de http2, que es un protocolo actualizado de http, el cual le añade velocidad de carga al usar una única conexión, la comprensión de las cabeceras (HEADERS) y el servicio de "server_push" (servicio streaming).
6. Finalmente se reinicia el servicio mediante "systemctl restart nginx" y usando el dominio "grupo07.mosorio.me" en un navegador web se puede apreciar que este redirige al protocolo https y usando http2.