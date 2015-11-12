This repository contains a reference java implementation of a Transport Network Emulator. It includes the emulator of a transport Node with GMPLS control capabilities. The Transport Node Emulator has a RSVP-TE process and an OSPF-TE daemon, as well as PCEP interface for remote instantiation of LSPs. The PCEP interface is stateful, so it reports its LSPs through that interface. The emulator is also distributed packaged in a virtual machine. The structure of the repository is shown in the next figure:
[![Network emulator](https://cloud.githubusercontent.com/assets/4171978/11127693/cfe0d89a-8975-11e5-9f64-5b4c5cab88a2.png)

The code can be installed from scratch on a machine. However, the netphony suite is also distributed in a virtual machine. Soon the image will be released.

