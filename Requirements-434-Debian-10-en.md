Back to overview [[Install-Tutorial-434-en|Install-Tutorial-434-en]]

The starting point is a new installation of Debian-10. <br>

## Enable the standard user root ##
Depending on the installation method, we do not have the root user or the standard user has no sudo rights.
Call up the root console with ctrl-alt-F3 (the terminal windows are called up with F1 to F6. Try it out if necessary.)
<pre>
usermod -aG root user-name
usermod -aG sudo user-name
</pre>
Back to Gnome login with alt-f1. <br>
!! Only after a reboot does our change become active and we can use sudo.

## Install the first software in the console ##
<pre>
sudo -i
apt update
apt-get dist-upgrade
</pre>
<pre>
apt install wget
apt install snapd
apt-get install net-tools
apt install nmap
apt install chromium chromium-l10n
snap install dbeaver-ce
snap install notepad-plus-plus
sudo apt install kdiff3
</pre>
<pre>
apt-get install git clang cmake make gcc g ++ libmariadbclient-dev mariadb-server libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev p7zip default-libmysqlclient-dev
apt-get install libace-6. * libace-dev
</pre>
You can skip the next step. It issues a lot of compile warnings and comments to help developers find bugs.
<pre>
update-alternatives --install/usr/bin/cc cc/usr/bin/clang 100
update-alternatives --install/usr/bin/c ++ c ++/usr/bin/clang 100
</pre>

## Install additional software under Gnome ##
<pre>
CMake
medit
</pre>

## Visual Studio Code: C ++ Source Code Editor and Intellisense Debugger ##
edit:
<pre>
sudo nano /etc/apt/sources.list.d/vscode.list
</pre>
Add line:
<pre>
deb [arch = amd64] http://packages.microsoft.com/repos/vscode stable main
</pre>
run in a console:
<pre>
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor> microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo apt-get update
sudo apt-get install code
</pre>
The editor can be started from the console with the name 'code'.

## Arkania add user ##
In this tutorial we do the core installation under the user name Arkania.
'Ark+000 +' serves as a password example

## MySQL ##
Start the MySQL service once to create all internal files.
<pre>
sudo service mysql restart
sudo service mysql stop
</pre>
We edit the mariaDB configuration
<pre>
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
</pre>
The following lines are used
<pre>
# * Basic Settings
bind-address = 0.0.0.0
default_authentication_plugin = mysql_native_password
# * Character sets
character-set-server = utf8
collation-server = utf8_general_ci
lower_case_table_names = 1
</pre>
We start the service again
<pre>
sudo service mysql restart
</pre>
and register us. The first time we don't need a password
<pre>
sudo service mysql restart
sudo mysql
</pre>
We add all other necessary names and privileges. As an an example:
<pre>
either: CREATE USER 'root'@'localhost' IDENTIFIED BY 'Ark+003 +';
or: UPDATE mysql.user SET plugin = '', password = 'Ark+003 +' WHERE user = 'root'
possibly: GRANT ALL privileges ON *. * TO 'root'@'localhost';

CREATE USER 'arkania'@'localhost' IDENTIFIED BY 'Ark+004 +';
GRANT ALL privileges ON *. * TO 'arkania'@'localhost';
CREATE USER 'arkania'@'%' IDENTIFIED BY 'Ark+004 +';
GRANT ALL PRIVILEGES ON *. * TO 'arkania'@'%';

CREATE USER 'standard user'@'localhost' IDENTIFIED BY 'Ark+005 +';
GRANT ALL PRIVILEGES ON *. * TO 'standard user'@'localhost';
CREATE USER 'standard user'@'%' IDENTIFIED BY 'Ark+005 +';
GRANT ALL privileges ON *. * TO 'standard user'@'%';
</pre>
A test to show us the data
<pre>
test with authentication_string
SELECT user, authentication_string, plugin, host FROM mysql.user;
test with password
SELECT user, password, plugin, host FROM mysql.user;
</pre>
Finally clean up and restart the service
<pre>
FLUSH PRIVILEGES;
sudo service mysql restart
</pre>
and increase the security of the server
<pre>
sudo mysql_secure_installation
</pre>

## the firewall ##
<pre>
sudo iptables -A INPUT -p tcp --destination-port 3306 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8085 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8081 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 3724 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 1119 -j ACCEPT
</pre>
Test calls to evaluate the firewall:
<pre>
iptables -L
ip a
in case of problems test different computers ...
test from this computer: sudo nmap -sS 127.0.0.1
test from other computer: sudo nmap -sS 192.168.xxx.xxx
test from other network: sudo nmap -sS 'xxxxx.spdns.de'
</pre>

## Openssl: ##
I have to log in for each user and call the following command once:
<pre>
ssh-keygen -b 2048 -t rsa
</pre>
This creates the folder /home/benutzer/.ssh and each new ssh key (private and public).
If you already have keys for certain users, you can simply overwrite them, but you must then change the rights for the local key.
<pre>
cd /home/benutzer/.ssh/
chmod 600 id_rsa
</pre>

#  mono ##
<pre>
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
sudo apt install mono-complete
</pre>



Back to overview [[Install-Tutorial-434-en|Install-Tutorial-434-en]]