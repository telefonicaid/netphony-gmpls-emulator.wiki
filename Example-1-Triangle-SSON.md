This is an example of a 3 SSON Nodes network with a PCE.

## Compilation
The first step is to build a Domain PCE, see [netphony-pce](https://github.com/telefonicaid/netphony-pce):
```
$> git clone https://github.com/telefonicaid/netphony-pce.git 
$> cd netphony-pce
$> mvn install
$> mvn package -P generate-autojar-PCE 
$> cd ..
```
The next step step is to build the rocksaw library to use raw sockets
```
$> git clone https://github.com/telefonicaid/netphony-pce.git 
$> cd netphony-topology
$> cd src/main/jni
```
 
     
''' 