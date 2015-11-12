In order to launch it and test the performance, the steps are the following:
* Launch the scenario you’re willing to test
* Validate that the PCE is working properly
* Enter in one of the nodes to launch a connection

# Folder structure

The PCE VM contains in the home the following folders:
* execution. This folder contains all script to run a scenario.
* scenario. Each subfolder in this folder is a scenario. It should contain the xml file with the nodes configuration.

# Launch the scenario 

Enter in VM with the PCE. The user is tid and the password userpops.

```
tid@pops:~$ cd execution
tid@pops:~/execution$ ./start_emulation.sh TriangleSSON
```

The folder execution contains a script called kill_emulation.sh and restart_emulation.sh [scenario_name] to kill the processes and to kill and start the scenario.

# Errors validation /PCE configuration

The Triangle SSON scenario has the topology shown in the next figure:
![Triangle SSON](https://cloud.githubusercontent.com/assets/4171978/11127697/d529e5a8-8975-11e5-875e-cfe0d0cb7a3d.png)

It’s necessary to note that six links should appear on this screen because the connection used is a star topology.

```
telnet 192.168.1.200 6666
PCE:>help
Available commands:
show topology
queue size
show reachability
set traces on
set traces off
show interDomain links
show sessions
send update
show lsps
quit

PCE:>show topology
Nodes: 
	/192.168.1.1
	/192.168.1.2
	/192.168.1.3


Intradomain Link list:
        /192.168.1.1:2-->/192.168.1.3:1 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.3:1-->/192.168.1.1:2 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.2:2-->/192.168.1.3:2 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.3:2-->/192.168.1.2:2 NumFibers = 1 Bitmap: {00000000                                                                    00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.1:1-->/192.168.1.2:1 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.2:1-->/192.168.1.1:1 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
PCE:>quit
bye!
Connection closed by foreign host.

```

## Node configuration

We can check that each node has the correct neighbours.
* tn1 will have the tn2 and tn3 neighbours.
* tn2 will have the tn1 and tn3 neighbours.
* tn3 will have the tn1 and tn2 neighbours.

As an example you can log in to the tn1 and you should see the following messages:

````
tid@pops:~$ telnet tn1 6666
Trying 192.168.1.1...
Connected to tn1.
Escape character is '^]'.
******************************************************* ROADM CONSOLE           USER INTERFACE ********************************************************

ROADM Main Menu:

        1) Configure ROADM (WSON)
        2) Configure ROADM (Flexigrid)
        3) Turn off the ROADM
        4) LSPs Management NODE
        5) Show Topology NODE

Please, choose an option
ROADM:>5
Nodes:
        /192.168.1.1
        /192.168.1.2
        /192.168.1.3
Intradomain Link list:
        /192.168.1.1:2-->/192.168.1.3:1 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
        /192.168.1.1:1-->/192.168.1.2:1 NumFibers = 1 Bitmap: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000} Reserved: {0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}
Interdomain Link list:

ROADM Main Menu:

        1) Configure ROADM (WSON)
        2) Configure ROADM (Flexigrid)
        3) Turn off the ROADM
        4) LSPs Management NODE
        5) Show Topology NODE

Please, choose an option
ROADM:>

```

## LSP creation

We can create the LSPs for each connection. First, we check if there are some LSPs established.

```
tid@pops:~$ telnet tn3 6666
Trying 192.168.1.3...
Connected to tn3.
Escape character is '^]'.
******************************************************* ROADM CONSOLE USER INTERFACE ********************************************************

ROADM Main Menu:

	1) Configure ROADM (WSON)
	2) Configure ROADM (Flexigrid)
	3) Turn off the ROADM
	4) LSPs Management NODE
	5) Show Topology NODE

Please, choose an option
ROADM:>4

Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back

print eros

quit



NODE:>show LSPs

Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back

print eros

quit

```

The show LSP command does not show any LSP. Now we run the "set LSP" command:

```
NODE:>set LSP

You chose ADD LSP
Insert the Destination Node ID Please: 192.168.1.1

Insert the bandwidth Please: 10000

Insert Bidirectionality Please (yes/no): yes

LSP being established
Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back

print eros

quit

NODE:>set LSP

You chose ADD LSP
Insert the Destination Node ID Please: 192.168.1.2

Insert the bandwidth Please: 10000

Insert Bidirectionality Please (yes/no): yes

LSP being established
Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back


print eros

quit


NODE:>show LSPs

LSP id: 1  ---->  Source: /192.168.1.3 - Destination: /192.168.1.1
LSP id: 2  ---->  Source: /192.168.1.3 - Destination: /192.168.1.2

Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back

print eros

quit

NODE:>quit
bye!
Connection closed by foreign host.
tid@pops:~$

```

To validate that the LSP has been created, we do a new telnet to tn1 or tn2.

```
tid@pops:~$ telnet tn1 6666
Trying 192.168.1.1...
Connected to tn1.
Escape character is '^]'.
******************************************************* ROADM CONSOLE USER  INTERFACE ********************************************************

ROADM Main Menu:

        1) Configure ROADM (WSON)
        2) Configure ROADM (Flexigrid)
        3) Turn off the ROADM
        4) LSPs Management NODE
        5) Show Topology NODE

Please, choose an option
ROADM:>4

Node Management Main Menu:

Available commands:

show LSPs
set LSP
teardown LSP
help
set traces on
set traces off
back

print eros

quit

NODE:>show LSPs

LSP id: 1  ---->  Source: /192.168.1.3 - Destination: /192.168.1.1
Node Management Main Menu:

```

