### Issue #1 Configuración de repositorios
***
1. Se ejecuta "yum repolist enabled" para informarnos de los repositorios que estan activos en el servidor.
2. Para chequear que todos los repositorios apuntaran al link entregado por el Prof. ([Link DI](http://ftp.inf.utfsm.cl/centos/)), se buscan los archivos de cada repositorio encontrado en el paso 1., que estan en el directorio "/etc/yum.repos.d".
3. Usando el comando "cat" para inspeccionar cada archivo, localizamos que el repositorio de epel tenia una URL que no apuntaba al servidor dicho anteriormente.
4. Usando el comando "vim" se pudo editar la URL del repositorio mencionado, apuntando al link correcto.
5. Al usar el comando "yum repolist -v" verificamos que la URL del repositorio de epel haya sido cambiado exitosamente. Cabe mencionar que los demas repositorio ya apuntaban  al link correcto.
6. Finalmente, se actualiza el sistema mediante el comando "yum update".

### Issue #2 Configuración de OpenSSH server
***
1. Lo primero fue agregar 2 usuarios, con useradd, estos son: fdasilva y famancil.
2. Se setearon contraseñas para cada usuario y se agregaron dentro del archivo /etc/sudoers, para ejecutar comandos como usuario root. 
3. Luego agregamos las llaves ssh de cada ordenador del usuario al archivo authorized_keys en la carpeta /.ssh.
4. Abrimos via vim /etc/ssh/sshd_config.
5. Dentro del archivo se modifico la linea "PasswordAuthentication yes" a "PasswordAuthentication no" y se modifica la linea "PubkeyAuthentication no" por "PubkeyAuthentication yes".
6. Finalmente, se reinicia el servicio sshd, con el comando "systemctl restart sshd".

### Issue #3 Múltiples discos
***
1. Usando el comando "lsblk" se ve los dos discos que tiene la maquina virtual.
2. Como se busca formatear todo el disco, no es necesario crear particiones por ende con el comando "mkfs.xfs /dev/sdb" se formatea el disco a pedir.
3. Para montar dicho disco formateado a xfs de forma manual, se usa el comando "mount /dev/sdb /srv" donde /srv es el punto donde se montara dicho disco.
4. Una vez montado esto, se aplica "vim /etc/fstab" para acceder al archivo donde se maneja el montaje de discos por cada vez que se reinicia el sistema.
5. Se agrega la linea "/dev/sdb /srv xfs defaults 0 0" la cual explica el lugar de disco a montar, el lugar donde se montara, el tipo de filesystem, las opciones que vienen por default, si se quiere que disco tenga un dump, y si es necesario que se chequee si el disco puede montarse antes de iniciar el sistema, siendo 1 para el caso root y 2 para los otros filesystems.
6. Finalmente se hace la prueba desmontando el disco con "umount /dev/sdb" y luego usando el comando "mount -a" para que vaya al archivo fstab y monte todos los discos que se encuentran ahí.

### Issue #4 Instalación de nginx
***
1. Se crea un repositorio en /etc/yum.repos.d/ con el nombre nginx.repo y se guarda la información del repositorio de nginx.
2. Se instala nginx mediante el comando "yum install nginx" (se instalara por el repo epel, ya que al usar yum install nginx --disablerepo=epel para instalarlo por el repo de nginx, ocurrio problemas y no se pudo instalar).
3. Finalmente se activa el servicio de nginx mediante "systemctl enable nginx" y "systemctl start nginx".

### Issue #5 Configuración de un serverblock
***
1. El primer paso fue crear los directorios mkdir -p /srv/www/test/
2. Luego se le otorgo los permisos correspondientes : chmod -R 755 /srv/www
2. Dentro de test, creamos el archivo index.html con el comando touch.
3. Luego con vim abrimos el index.html y copiamos un código simple en html.
4. El siguiente fue crear una carpeta conf.d en /etc/nginx/ donde colocaremos los serverblocks.
5. Con touch creamos server.conf y copiamos el código entregado en la documentación.
6. con vim modificamos server.conf. El sever_name sera: grupo07.mosorio.me y la ruta /srv/www/test.
7. Para que nuestros cambios tengan efecto reiniciamos ngnix: systemctl restart nginx
8. Finalmente modificamos el archivo hosts. Y colocamos la ip 127.0.0.1 a grupo07.mosorio.me.

### Issue #6 Seguridad Mandatory Access Control
***
1. Se instalan los complementos de SElinux, con "yum install setroubleshoot setools".
2. Con el comando "sealert -a /var/log/audit/audit.log" se ven los logs, donde se encuentra la denegación que aplica SElinux con ciertos contextos de seguridad, y como solucionarlo.
3. Como aconsejo SElinux, aplicamos restorecon -v '/srv/www/test/index.html'. De esa forma se configura la politica para aceptar la pagina index.html (que era el problema que entregaba SElinux).
4. Finalmente con el comando "curl grupo07.mosorio.me" podemos ver la pagina que creamos en el issue #5.

### Issue #7 Instalación de aplicación
*** 
1. Se instala nodejs mediante "yum install nodejs".
2. Se instala git mediante "yum install git".
3. Se clona el repositorio de dictionary-server mediante "git clone git@github.com:brendandburns/dictionary-server.git" en el directorio /srv.
4. Se cambia el dueño de la carpeta a famancil mediante "chown -R famancil /srv/dictionary-server".
5. Se instala el manejador de procesos de NodeJS, PM2. Mediante el comando "npm install pm2 -g". 
6. Se inicia el servicio de dictionary-server con el comando "pm2 start /srv/dictionary-server/server.js.
7. Finalmente se prueba si subió el servidor mediante "curl localhost:8080/readyz".

### Issue #8 Nginx proxypass
*** 
1. Usando lo aprendido en el issue #5, se crea un nuevo serverblock "dictserver.conf".
2. Usando los mismos datos que tiene "server.conf", se cambia el server_name por dict.grupo07.mosorio.me.
3. En la parte de "location /{}", se cambia todo para poner la proxy pass del servicio de NodeJS subido en el issue #7, al poner "proxy_pass http://127.0.0.1".
4. Finalmente en /etc/hosts, se agrega la linea para asociar el dns dict.grupo07.mosorio.me a la ip 127.0.0.1.
5. Tuvimos problemas al probar el sistema mediante curl, teniendo respuestas como Bad Request. (se uso "curl dict.grupo07.mosorio.me" y "curl dict.grupo07.mosorio.me:80").