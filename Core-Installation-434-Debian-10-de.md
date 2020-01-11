Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)

## Erstelle einen eigenen Benutzer für den Emulator
und wechsle zu diesem Benutzer
<pre>
sudo adduser arkania
sudo su arkania
</pre>
Erstelle die benötigten Verzeichnisse
<pre>
mkdir arkcore-434
cd $HOME/arkcore-434
mkdir build.d
mkdir server.d
mkdir server.d/data
</pre>
Bemerkung: Wenn $HOME nicht funktioniert, dann logge Dich aus und mit dem Benutzer arkania neu an.<br>

Klone den Emulator
<pre>
git clone -b master git://github.com/gpn39f/ArkCORE-434.git core
</pre>
Konfiguriere den Emulator (for debugging add: -DCMAKE_BUILD_TYPE=Debug)
<pre>
cmake -S $HOME/arkcore-434/core -B $HOME/arkcore-434/build.d -DCMAKE_INSTALL_PREFIX=/$HOME/arkcore-434/server.d -DTOOLS=0 -DSCRIPTS=1
</pre>
Compilieren und Installieren
<pre>
cd $HOME/arkcore-434/build.d
make -j (Anzahl der CPU Kerne.. Beispiel make -j 4)
make install
</pre>
Kopiere die Konfigurationsdateien
<pre>
cd $HOME/arkcore-434/server.d/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $HOME/arkcore-434/server.d
</pre>

Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)