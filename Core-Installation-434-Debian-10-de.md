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
mkdir build.r
mkdir server.r
mkdir server.r/data
mkdir server.r/log
mkdir server.r/log/gm
</pre>
Bemerkung1: Wenn $HOME nicht funktioniert, dann logge Dich aus und mit dem Benutzer arkania neu an.<br>
Bemerkung2: Wer release und debug Versionen benötigt, kann dafür Verzeichnisse mit Endungen .r und .d erstellen<br><br>
Klone den Emulator
<pre>
git clone -b master git://github.com/gpn39f/ArkCORE-434.git core
</pre>
Konfiguriere den Emulator (für debug ersetze .r zu .d und erweitere um: -DCMAKE_BUILD_TYPE=Debug)
<pre>
cmake -S $HOME/arkcore-434/core -B $HOME/arkcore-434/build.r -DCMAKE_INSTALL_PREFIX=/$HOME/arkcore-434/server.r -DTOOLS=0 -DSCRIPTS=1
</pre>
Compilieren und Installieren
<pre>
cd $HOME/arkcore-434/
rm -rf build.r
cd $HOME/arkcore-434/build.r
make -j (Anzahl der CPU Kerne plus 1.. Beispiel make -j 5)
make install
</pre>
Kopiere die Konfigurationsdateien
<pre>
cd $HOME/arkcore-434/server.r/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $HOME/arkcore-434/server.r
</pre>

Zurück zur Übersicht [Installations Anleitung](/gpn39f/ArkCORE-434/wiki/Installations-Anleitungen-434-de)