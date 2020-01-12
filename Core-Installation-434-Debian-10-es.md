Volver a la descripción general [[Tutorial de instalación|Install-Tutorial-434-es]]

## Crea tu propio usuario para el emulador
y cambia a este usuario
<pre>
sudo adduser arkania
sudo su arkania
</pre>
Crea los directorios necesarios
<pre>
mkdir arkcore-434
cd $HOME/arkcore-434
mkdir build.r
mkdir server.r
mkdir server.r/data
mkdir server.r/log
mkdir server.r/log/gm
</pre>
Nota 1: Si $HOME no funciona, cierre sesión y vuelva a iniciar sesión con el usuario arkania. <br>
Nota 2: Si necesita versiones de lanzamiento y depuración, puede crear directorios con extensiones .r y .d <br> <br>
Clonar el emulador
<pre>
git clone -b master git://github.com/gpn39f/ArkCORE-434.git core
</pre>
Configure el emulador (para la depuración, reemplace .r por .d y agregue: -DCMAKE_BUILD_TYPE = debug)
<pre>
rm -rf build.r
mkdir build.r
cmake -S $HOME/arkcore-434/core -B $HOME/arkcore-434/build.r -DCMAKE_INSTALL_PREFIX =/$HOME/arkcore-434/server.r -DTOOLS = 0 -DSCRIPTS = 1
</pre>
Compilar e instalar
<pre>
cd $HOME/arkcore-434/build.r
make -j (número de núcleos de CPU más 1 .. ejemplo make -j 5)
make installBack to overview [[Instrucciones de instalación|Install-Tutorial-434-es]]

## Crea tu propio usuario para el emulador
y cambia a este usuario
<pre>
sudo adduser arkania
sudo su arkania
</pre>
Crea los directorios necesarios
<pre>
mkdir arkcore-434
cd $HOME/arkcore-434
mkdir build.r
mkdir server.r
mkdir server.r/data
mkdir server.r/log
mkdir server.r/log/gm
</pre>
Nota 1: Si $HOME no funciona, cierre sesión y vuelva a iniciar sesión con el usuario arkania. <br>
Nota 2: Si necesita versiones de lanzamiento y depuración, puede crear directorios con extensiones .r y .d <br> <br>
Clonar el emulador
<pre>
git clone -b master git://github.com/gpn39f/ArkCORE-434.git core
</pre>
Configure el emulador (para la depuración, reemplace .r por .d y agregue: -DCMAKE_BUILD_TYPE = debug)
<pre>
rm -rf build.r
mkdir build.r
cmake -S $HOME/arkcore-434/core -B $HOME/arkcore-434/build.r -DCMAKE_INSTALL_PREFIX =/$HOME/arkcore-434/server.r -DTOOLS = 0 -DSCRIPTS = 1
</pre>
Compilar e instalar
<pre>
cd $HOME/arkcore-434/build.r
make -j (número de núcleos de CPU más 1 .. ejemplo make -j 5)
hacer instalar
</pre>
Copie los archivos de configuración
<pre>
cd $HOME/arkcore-434/server.r/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $HOME/arkcore-434/server.r
</pre>

Volver a la descripción general [[Instrucciones de instalación|Install-Tutorial-434-es]]
</pre>
Copie los archivos de configuración
<pre>
cd $HOME/arkcore-434/server.r/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $HOME/arkcore-434/server.r
</pre>

Volver a la descripción general [[Tutorial de instalación|Install-Tutorial-434-es]]