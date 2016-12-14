This is an example of a 3 SSON Nodes network with a PCE.

## Compilation and install
The following instructions allows you to compile and install all the software needed.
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
$> git clone https://github.com/telefonicaid/netphony-topology.git 
$> cd netphony-topology
$> mvn install
$> cd src/main/jni
```
- **Build "librocksaw" in Mac OSX:**

Set up your JAVA_HOME path:

```
$> export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_31.jdk/Contents/Home
```
Then, make
```
$> make
```
In Mac OSX, librocksaw.jnilib will be created. In linux, librocksaw.so will be created.
Copy the file to a directory, for example, the target directory.
For Mac OSX:
```
$> cp librocksaw.jnilib ../../../target/
$> cd ../../../../
```
- **Build "librocksaw" in Linux:**

Set the JDK_HOME path using:

```
export JDK_HOME=/usr/lib/jvm/java-8-oracle/
```
Then, make:
```
make
```

The, librocksaw.so will be created.
Copy the file to a directory, for example, the target directory.
```
$> cp librocksaw.so ../../../target/
$> cd ../../../../
```
The next step step is to build the Transport Node Emulator.
```
$> git clone https://github.com/telefonicaid/netphony-gmpls-emulator.git 
$> cd netphony-gmpls-emulator
$> mvn install
$> mvn package -P generate-autojar
```
Now, all the code is ready.
# Run 
First of all, configure the addresses of PCE and Node1. If you use the same machine to run everything, set aliases in the loopback interface.
Then, run the PCE
```
$> cd target/example1_Triangle_SSON/PCE
$> sudo java -Dlog4j.configurationFile=log4j2.xml -Djava.library.path=../../../../netphony-topology/target  -jar ../../../../netphony-pce/target/PCE-jar-with-dependencies.jar PCEServerConfiguration_SSON.xml
```
Then, run one Node (Node1)
```
$> cd ../Node1
$> sudo java -Dlog4j.configurationFile=log4j2.xml -Djava.library.path=../../../../../../EJEMPLO_NETPHONY/netphony-topology/target/ -jar ../../Emulator-jar-with-dependencies.jar defaultConfiguration.properties myNode.properties
```
