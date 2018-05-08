ROPGenerator - Quick Starting Guide
===================================

This Wiki explains how to use ROPGenerator. The tool is developed to achieve two main tasks: 

- **Find gadgets easily**: you can specify a semantic operation you want to perform and ROPGenerator will automatically find suitable gadgets and/or ropchains 

- **Build exploits automatically**: you can use different strategies to create a full exploit by using built-in exploit and payload delivery strategies


Find gadgets
============
Load a binary
--------------------
The first step is to load gadgets from the binary you want to exploit. This is done with the '**load**' command:  

	>>> load /your/binary/goes/here

This command runs ROPgadget to extract gadgets from the binary. Then, all the gadgets are analysed, their semantics are computed, and they are stored in a gadget database. 

Make semantic queries
---------------------
You can use the '**find**' command to find gadgets and ropchains. You need to specify an operation you want to achieve and ROPGenerator will generate a suitable ropchain. 
Supported expressions are:
- reg = reg +/- cst 
- reg = mem(reg +/- cst)
- mem( reg +/- cst ) = reg +/- cst

Examples : 

	>>> find rax=rbx
	>>> find mem(rax+0x18)=rbx
	>>> find rbx = mem(rsp+8) 

If you are unsure about what registers are available, use the '**registers**' command. 
To make a more specific search, you can use different options with the '**find**' command:

- **-b,--bad-bytes**: specifies a list of bytes that are forbidden in the gadget addresses
- **-k, --keep-regs**: specifies a list of registers that should not be modified by the generated ropchain
- **-f, --output-format**: specifies the output format for the ropchain. So far you can choose between *console* (the normal console pretty output), and *python* (so that it is easy to use it in a python exploit script) 

Examples: 

	>>> find --bad-bytes 0F,0A,56  rcx=rdx
	>>> find --keep-regs rax,rbx  mem(rax)=rdx
	>>> find --output-format python  rax=mem(rsp)

Build exploits
===============
Once you loaded a binary, you can use the **exploit** command to automatically build an exploit. ROPGenerator offers different exploit methods that you can use. 

- **run-payload**: deliver a payload in an executable memory area and jump to execute it
- **call**: call a system function with an interrupt/syscall
- more are coming ! 

To tune your exploit, you can use some options:

- **-v,--verbose**: prints information about what ROPGenerator is doing to build the exploit
- **-f, --output-format**: specifies the output format for the exploit. So far you can choose between *console* (the normal console pretty output), and *python* (so that it is easy to use it in a python exploit script) 

Example: 

	>>> exploit --verbose --output-format python run-payload

In addition, ROPGenerator offers an embedded payload database containing payloads to use in your exploits. You can manage those payloads with the '**payload**' command (add your own payloads, remove them, etc). 

Method 'run-payload'
--------------------
The **run-payload** strategy tries to make the .bss RWX by calling mprotect, then copy a payload into this memory area and jump to execute it. To use the run-payload strategy, you have to run the following: 

 	>>> payload select        (select a payload to execute)
	>>> exploit run-payload   (build exploit with run-payload strategy)

Method 'call'
-------------
In devlopment, it is coming soon ;) 




			

