Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)

Ausgangspunkt ist eine neue Installation von Debian-10.<br>

## Dem Standard-User Root ermöglichen ##
Je nach Installation-Weise haben wir keinen Benutzer root bzw. der Standard-User hat keine sudo Rechte.
Root Konsole aufrufen mit ctrl-alt-F3  (die Terminal Fenster werden mit F1 bis F6 aufgerufen. evt ausprobieren.) 
<pre>
usermod -aG root frank
usermod -aG sudo frank
</pre>
Zurück zur Gnome-Anmeldung mit alt-f1.<br>
!! Erst nach einem Reboot wird unsere Änderung aktiv und wir können sudo benutzen.

## Erste Software in Konsole installieren ##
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
</pre>
<pre>
apt-get install git clang cmake make gcc g++ libmariadbclient-dev mariadb-server libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev p7zip default-libmysqlclient-dev 
apt-get install libace-6.* libace-dev
</pre>
Den nächsten Schritt kann man überspringen. Er gibt sehr viele Warnungen und Bemerkungen beim Compilieren aus, die den Entwicklern helfen Fehler zu finden. 
<pre>
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang 100
</pre>

## Weitere Software unter Gnome installieren ##
<pre>
CMake
medit
</pre>

## Visual Studio Code: C++ Source-Code Editor und Intellisense Debugger ##
edit:
<pre>
sudo nano /etc/apt/sources.list.d/vscode.list 
</pre>
Zeile hinzufügen:
<pre>
deb [arch=amd64] http://packages.microsoft.com/repos/vscode stable main
</pre>
in einer Konsole ausführen:
<pre>
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo apt-get update
sudo apt-get install code
</pre>
Der Editor kann von der Konsole mit dem namen 'code' gestartet werden.

## Arkania Benutzer hinzufügen ##
In diesem Tutorial machen wir die Core Installation unter dem User-Namen Arkania.
Als Passwort-Beispiel dient 'Ark+000+'

## MySQL ##
Starte den MySQL Dienst einmal, um alle internen Dateien zu erzeugen. 
<pre>
sudo service mysql restart
sudo service mysql stop
</pre>
Wir editieren die mariaDB Konfiguration
<pre>
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
</pre>
Folgende Zeilen werden gebraucht
<pre>
# * Basic Settings
	bind-address = 0.0.0.0
	default_authentication_plugin = mysql_native_password
# * Character sets
	character-set-server   = utf8
	collation-server       = utf8_general_ci
	lower_case_table_names = 1
</pre>
Wir starten den Dienst wieder
<pre>
sudo service mysql restart
</pre>
und melden uns an. Das erste mal benötigen wir kein Passwort
<pre>
sudo service mysql restart
sudo mysql
</pre>
Wir fügen alle weiteren nötigen Namen und Privilegien hinzu. Als Beispiel:
<pre>
entweder:  CREATE USER 'root'@'localhost' IDENTIFIED BY 'Ark+003+';
oder:      UPDATE mysql.user SET plugin='', password='Ark+003+' WHERE user='root'   
eventuell: GRANT ALL privileges ON *.* TO 'root'@'localhost';

CREATE USER 'arkania'@'localhost' IDENTIFIED BY 'Ark+004+';
GRANT ALL privileges ON *.* TO 'arkania'@'localhost';
CREATE USER 'arkania'@'%' IDENTIFIED BY 'Ark+004+';
GRANT ALL PRIVILEGES ON *.* TO 'arkania'@'%';

CREATE USER 'standard-benutzer'@'localhost' IDENTIFIED BY 'Ark+005+';
GRANT ALL PRIVILEGES ON *.* TO 'standard-benutzer'@'localhost';
CREATE USER 'standard-benutzer'@'%' IDENTIFIED BY 'Ark+005+';
GRANT ALL privileges ON *.* TO 'standard-benutzer'@'%';
</pre>
Ein Test um uns die Daten anzuzeigen
<pre>
test mit authentication_string
SELECT user,authentication_string,plugin,host FROM mysql.user;
test mit password
SELECT user,password,plugin,host FROM mysql.user;
</pre>
Abschließend aufräumen und den Dienst neu starten
<pre>
FLUSH PRIVILEGES;
sudo service mysql restart
</pre>
und die Sicherheit des Servers erhöhen
<pre>
sudo mysql_secure_installation
</pre>

## Die Firewall ##
<pre>
sudo iptables -A INPUT -p tcp --destination-port 3306 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8085 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 8081 -j ACCEPT
sudo iptables -A INPUT -p tcp --destination-port 3724 -j ACCEPT     
sudo iptables -A INPUT -p tcp --destination-port 1119 -j ACCEPT
</pre>
Test-Aufrufe um die Firewallzu bewerten:
<pre>
iptables -L
ip a
bei problemen test von verschiedenen computers machen...
test from this computer: sudo nmap -sS 127.0.0.1
test from other computer: sudo nmap -sS 192.168.xxx.xxx
test from other network: sudo nmap -sS 'xxxxx.spdns.de'
</pre>

## Openssl :  ##
Für jeden Benutzer muss ich mich einloggen und einmalig folgenden Befehl aufrufen:
<pre>
ssh-keygen -b 2048 -t rsa
</pre>
Damit sind der Ordner /home/benutzer/.ssh und jeweils neue ssh Schlüssel (private und öffentlich) erstellt.
Wer für bestimmte Benutzer schon Schlüssel hat, kann sie einfach überschreiben, muss danach aber die Rechte für den lokalen Schlüssel ändern. 
<pre>
cd /home/benutzer/.ssh/
chmod 600 id_rsa
</pre>


Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)

