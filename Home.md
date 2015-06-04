Welcome to the redbank_vm wiki!

Red Bank VM is designed to run bytecode on microcontrollers compiled from Javascript.

To keep things simple and cost effective, compiling and running javascript directly on microcontroller is not planned. Unless there is a strong reason, I will keep this design rule.

Unlike java, there is no standard bytecode definition for Javascript. This leaves me the great flexibility to design the VM, to tune performance and to make trade-offs.

Red Bank vm is designed from scratch. It is also specifically designed for the Javascript language model. There are many theories and tricks.

Red Bank vm is aimed to run on device with 128K SRAM or more.


