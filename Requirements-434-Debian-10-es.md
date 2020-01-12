Volver a la descripción general [[Install-Tutorial-434-es|Install-Tutorial-434-es]]

El punto de partida es una nueva instalación de Debian-10. <br>

## Habilite la raíz de usuario estándar ##
Dependiendo del método de instalación, no tenemos el usuario root o el usuario estándar no tiene derechos de sudo.
Llame a la consola raíz con ctrl-alt-F3 (las ventanas de terminal se invocan con F1 a F6. Pruébelo si es necesario).
<pre>
usermod -aG nombre de usuario raíz
usermod -aG sudo nombre-usuario
</pre>
Volver a inicio de sesión de Gnome con alt-f1. <br>
!! Solo después de un reinicio nuestro cambio se activa y podemos usar sudo.

## Instale el primer software en la consola ##
<pre>
sudo -i
actualización apta
apt-get dist-upgrade
</pre>
<pre>
apt install wget
apt install snapd
apt-get install net-tools
apt install nmap
apt install chromium chromium-l10n
instalación rápida dbeaver-ce
complemento instalar notepad-plus-plus
</pre>
<pre>
apt-get install git clang cmake make gcc g++ libmariadbclient-dev mariadb-server libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev p7zip default-libmysqlclient-dev
apt-get install libace-6. * libace-dev
</pre>
Puedes saltarte el siguiente paso. Emite muchas advertencias y comentarios de compilación para ayudar a los desarrolladores a encontrar errores.
<pre>
actualización-alternativas --instalar/usr/bin/cc cc/usr/bin/clang 100
actualización-alternativas --instalar/usr/bin/c++ c++/usr/bin/clang 100
</pre>

## Instalar software adicional en Gnome ##
<pre>
CMake
meditar
</pre>

## Código de Visual Studio: editor de código fuente C++ y depurador Intellisense ##
editar:
<pre>
sudo nano/etc/apt/sources.list.d/vscode.list
</pre>
Añadir línea:
<pre>
deb [arch = amd64] http://packages.microsoft.com/repos/vscode stable main
</pre>
correr en una consola:
<pre>
curl https://packages.microsoft.com/keys/microsoft.asc|gpg --dearmor> microsoft.gpg
sudo mv microsoft.gpg/etc/apt/trusted.gpg.d/microsoft.gpg
sudo apt-get update
código de instalación de sudo apt-get
</pre>
El editor se puede iniciar desde la consola con el nombre 'código'.

## Arkania agregar usuario ##
En este tutorial hacemos la instalación principal con el nombre de usuario Arkania.
'Ark+000+' sirve como ejemplo de contraseña

## MySQL ##
Inicie el servicio MySQL una vez para crear todos los archivos internos.
<pre>
servicio sudo reinicio mysql
servicio de sudo mysql stop
</pre>
Editamos la configuración de mariaDB
<pre>
sudo nano/etc/mysql/mariadb.conf.d/50-server.cnf
</pre>
Se utilizan las siguientes líneas.
<pre>
# * Ajustes básicos
dirección de enlace = 0.0.0.0
default_authentication_plugin = mysql_native_password
# * Conjuntos de caracteres
conjunto de caracteres-servidor = utf8
servidor-intercalación = utf8_general_ci
lower_case_table_names = 1
</pre>
Comenzamos el servicio nuevamente
<pre>
servicio sudo reinicio mysql
</pre>
y regístranos. La primera vez que no necesitamos contraseña
<pre>
servicio sudo reinicio mysql
sudo mysql
</pre>
Agregamos todos los demás nombres y privilegios necesarios. Como un ejemplo:
<pre>
ya sea: CREAR USUARIO 'root'@'localhost' IDENTIFICADO POR 'Ark+003+';
o: ACTUALIZAR mysql.user SET plugin = '', contraseña = 'Ark+003+' WHERE user = 'root'
posiblemente: OTORGUE TODOS los privilegios *.* TO 'root'@'localhost';

CREAR USUARIO 'arkania'@'localhost' IDENTIFICADO POR 'Ark+004+';
CONCEDE TODOS los privilegios *.* A 'arkania'@'localhost';
CREAR USUARIO 'arkania'@'%' IDENTIFICADO POR 'Ark+004+';
OTORGA TODOS LOS PRIVILEGIOS EN *.* A 'arkania'@'%';

CREAR USUARIO 'usuario estándar'@'localhost' IDENTIFICADO POR 'Ark+005+';
OTORGA TODOS LOS PRIVILEGIOS EN *.* TO 'usuario estándar'@'localhost';
CREAR USUARIO 'usuario estándar'@'%' IDENTIFICADO POR 'Ark+005+';
CONCEDE TODOS los privilegios *.* TO 'usuario estándar'@'%';
</pre>
Una prueba para mostrarnos los datos
<pre>
prueba con autenticación_cadena
SELECT user, authentication_string, plugin, host FROM mysql.user;
prueba con contraseña
SELECT user, password, plugin, host FROM mysql.user;
</pre>
Finalmente limpie y reinicie el servicio
<pre>
ENJUAGUE PRIVILEGIOS;
servicio sudo reinicio mysql
</pre>
e incrementar la seguridad del servidor
<pre>
sudo mysql_secure_installation
</pre>

## el firewall ##
<pre>
sudo iptables -A INPUT -p tcp --destination-port 3306 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8085 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8081 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 3724 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 1119 -j ACCEPT
</pre>
Probar llamadas para evaluar el firewall:
<pre>
iptables -L
ip a
en caso de problemas, pruebe diferentes computadoras ...
prueba desde esta computadora: sudo nmap -sS 127.0.0.1
prueba desde otra computadora: sudo nmap -sS 192.168.xxx.xxx
prueba desde otra red: sudo nmap -sS 'xxxxx.spdns.de'
</pre>

## Openssl: ##
Tengo que iniciar sesión para cada usuario y llamar al siguiente comando una vez:
<pre>
ssh-keygen -b 2048 -t rsa
</pre>
Esto crea la carpeta/home/benutzer/.ssh y cada nueva clave ssh (privada y pública).
Si ya tiene claves para ciertos usuarios, simplemente puede sobrescribirlas, pero luego debe cambiar los derechos de la clave local.
<pre>
cd/home/benutzer/.ssh/
chmod 600 id_rsa
</pre>


Volver a la descripción general [[Install-Tutorial-434-es|Install-Tutorial-434-es]]