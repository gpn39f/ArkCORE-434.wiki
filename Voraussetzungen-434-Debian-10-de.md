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
</pre>
<pre>
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang 100
apt-get install libace-6.* libace-dev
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
Als Passwort-Beispiel dient 'Ark+000+a'

Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)

