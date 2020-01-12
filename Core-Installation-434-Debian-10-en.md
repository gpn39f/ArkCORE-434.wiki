Back to overview [[Installation Tutorial|Install-Tutorial-434-en]]

## Create your own user for the emulator
and switch to this user
<pre>
sudo adduser arkania
sudo su arkania
</pre>
Create the necessary directories
<pre>
mkdir arkcore-434
cd $ HOME/arkcore-434
mkdir build.r
mkdir server.r
mkdir server.r/data
mkdir server.r/log
mkdir server.r/log/gm
</pre>
Note1: If $ HOME doesn't work, log out and log in again with the user arkania. <br>
Note2: If you need release and debug versions, you can create directories with extensions .r and .d <br> <br>
Clone the emulator
<pre>
git clone -b master git: //github.com/gpn39f/ArkCORE-434.git core
</pre>
Configure the emulator (for debug replace .r to .d and add: -DCMAKE_BUILD_TYPE = debug)
<pre>
rm -rf build.r
mkdir build.r
cmake -S $ HOME/arkcore-434/core -B $ HOME/arkcore-434/build.r -DCMAKE_INSTALL_PREFIX =/$ HOME/arkcore-434/server.r -DTOOLS = 0 -DSCRIPTS = 1
</pre>
Compile and install
<pre>
cd $ HOME/arkcore-434/build.r
make -j (number of CPU cores plus 1 .. example make -j 5)
make installBack to overview [[Installation Instructions|Install-Tutorial-434-en]]

## Create your own user for the emulator
and switch to this user
<pre>
sudo adduser arkania
sudo su arkania
</pre>
Create the necessary directories
<pre>
mkdir arkcore-434
cd $ HOME/arkcore-434
mkdir build.r
mkdir server.r
mkdir server.r/data
mkdir server.r/log
mkdir server.r/log/gm
</pre>
Note1: If $ HOME doesn't work, log out and log in again with the user arkania. <br>
Note2: If you need release and debug versions, you can create directories with extensions .r and .d <br> <br>
Clone the emulator
<pre>
git clone -b master git: //github.com/gpn39f/ArkCORE-434.git core
</pre>
Configure the emulator (for debug replace .r to .d and add: -DCMAKE_BUILD_TYPE = debug)
<pre>
rm -rf build.r
mkdir build.r
cmake -S $ HOME/arkcore-434/core -B $ HOME/arkcore-434/build.r -DCMAKE_INSTALL_PREFIX =/$ HOME/arkcore-434/server.r -DTOOLS = 0 -DSCRIPTS = 1
</pre>
Compile and install
<pre>
cd $ HOME/arkcore-434/build.r
make -j (number of CPU cores plus 1 .. example make -j 5)
make install
</pre>
Copy the configuration files
<pre>
cd $ HOME/arkcore-434/server.r/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $ HOME/arkcore-434/server.r
</pre>

Back to overview [[Installation Instructions|Install-Tutorial-434-en]]
</pre>
Copy the configuration files
<pre>
cd $ HOME/arkcore-434/server.r/etc
cp worldserver.conf.dist worldserver.conf
cp authserver.conf.dist authserver.conf
cd $ HOME/arkcore-434/server.r
</pre>

Back to overview [[Installation Tutorial|Install-Tutorial-434-en]]