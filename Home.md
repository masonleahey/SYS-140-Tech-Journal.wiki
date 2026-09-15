# Welcome to the SYS-140-Tech-Journal wiki!
Here I will keep track of my Labs and Notes from SYS-140, Operating System Fundamentals. Some of the materials here will likely be copied from my notes, online sources, textbooks, or other Champlain resources.

## Week 1 (Configuring Virtual Machines):

**Summary** - In this lab we configured our Windows and Linux VM's which we will use for the rest of the course. We got familiar with VMWare PRO, creating the VM's using the ISO files we have. We didn't do much once we started the VM's, but it was cool to setup the tools we'll be using for the rest of the year.

**Terms:**  

Ubuntu: The distribution of Linux we are using   

Virtualization: Separating the hardware on one machine into multiple 'virtual' partitions, usually used to run multiple systems at once. (One big server -> 100 small ones, Desktop running one OS -> Same hardware, split into any amount of systems, but always including the original)




### **Required Tasks**

Once we installed windows, we had to use command prompt to turn off our internet connection and bypass the Microsoft login (command used: OOBE\BYPASSNRO)

Once Linux opened, we still had to install and create our accounts

### **Problems**

Thankfully I had no issues with this lab.


## Week 2 (The CPU):

**Summary** - In this lab we used a CPU simulation software to become more familiar with how CPU's process data. We learned how values need to load into the registers before any operations are done, and what some of those operations looked like. We also were introduced to flags.

Terms:

Logical Operations: And, Or, Nor, Nand, XOR

And - both are true
Or - one is true
Not - flips every bit, doesn't require two inputs, it just flips whatever is given to it (dont rly understand)
Nor - flipped results of or
Nand - flipped results of and
Xor (exclusive or) - Or, but if both signals are true, it returns false
XNor (exclusive nor) - Nor, but returns true if both inputs are true

Questions:

1. What must you do with data in order for a CPU to perform functions on it?

It must get to the CPU's registers.

2. Where does data go while the CPU is working on it?

While being processed, the data will either sit in the registers or in cache.


3. What are flags and what are they used for?

Flags are single bits which determine whether the previous calculation resulted in a negative value, a value worth 0, or if there was an overflow. These flags assist in speeding up the decision making process.


