ROPGenerator - Quick Starting Guide
===================================

This Wiki explains how to use ROPGenerator. ROPGenerator was designed to efficiently find gadgets that fulfill semantic requirements that the user wants, and to automatically chain them together if necessary.

The first thing to with ROPGenerator is to load gadgets from the binary you want to exploit. This is done with the '**load**' command:  

	>>> load /your/binary/here

This command runs ROPgadget to extract gadgets from the binary. All the gadgets are analyzed, and they are stored in a gadget database. 

After loading gadgets, you can enter one of the two main modes:  

- **Semantic mode**: where you can specify a semantic operation you want to perform and ROPGenerator will automatically find suitable gadgets and/or ropchains for you 

- **Exploit mode**: where you can use different strategies to create a full exploit by using built-in exploit and payload delivery strategies, or make some high level operations, like function calls or syscalls

Semantic Mode
=============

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
To make a more specific search, you can use different options with the '**find**' command. Some examples are listed below:

- **-b,--bad-bytes**: specifies a list of bytes that are forbidden in the gadget addresses
- **-k, --keep-regs**: specifies a list of registers that should not be modified by the generated ropchain
- **-f, --output-format**: specifies the output format for the ropchain. So far you can choose between *console* (the normal console pretty output), and *python* (so that it is easy to use it in a python exploit script) 

Examples: 

	>>> find --bad-bytes 0F,0A,56  rcx=rdx
	>>> find --keep-regs rax,rbx  mem(rax)=rdx
	>>> find --output-format python  rax=mem(rsp)

Exploit mode
===============
Once you loaded a binary, you can use the **exploit** mode to do more 'high-level' operations. The **exploit** mode offers several commands: **sheklcode**, **call**, **syscall**, and **pwn**.  

'call' and 'syscall' commands
-----------------------------
Two useful commands: 
- **call*: call a function by using it's PLT entry 
- **syscall**: make a syscall by using the function if in PLT or setting the right registers with a 'syscall'  or 'int80' type of instructions 

'pwn' command
--------------
The **pwn** command builds a whole exploitation payload. You can use different exploitation strategies, described below (so far, only one strategy is available): 
- **deliver-shellcode**: this strategy tries to make some memory executable with mprotect(), then copy a shellcode in it and jump to the shellcode 

*More strategies are coming soon !*

You can also tune your exploits with different options. Some examples are given below:

- **-v,--verbose**: prints information about what ROPGenerator is doing to build the exploit
- **-f, --output-format**: specifies the output format for the exploit. So far you can choose between *console* (the normal console pretty output), and *python* (so that it is easy to use it in a python exploit script) 
- **-o, --output-file**: output the exploit in a file
- **-pl, --padding-len**: length of padding before the ropchain starts

'shellcode' command
-------------------
The **shellcode** command enables you to manage a small shellcode collection inside ROPGenerator so that you can use them when exploiting with the **pwn** command. 

---------
If something remains unclear, simply use the '**help**' command in ROPGenerator, it should give you all the necessary info. Good pwn ! 




			

