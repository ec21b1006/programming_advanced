# Memory & Architectures facts

## The architecture (or address bus) decides how much RAM will be used by the CPU.

Technically, it's the size of the address bus that limits your physical memory size. Interestingly, most x64 CPUs actually have a 48 bit bus instead of a 64 bit bus, so their address space is actually limited to 2<sup>48,</sup> but their registers are the standard sizes and their data buses may be different sizes to support those registers.

"Address space" is simply a set (mathematical) of numbers that can be assigned to identify a memory block. In RAM, data is stored in registers each represents 1 byte (8 bit usually). Each register has a hardware imprinted address which is basically the serial number of the register starting from 0. The serial number is not part of the memory and the explanation about how it's implemented in hardware is going to be difficult. For now, just understand that RAM has registers with serial numbers like register 0, register 1, register 2.... When you put a data bye in an address, say 0x00000000, that byte is stored in the register 0 (the address).

Now, a 32 bit system means that it can use numbers upto 32 bits. That means that the system can read and write only upto 32 bits (integers). That is how many registers in the RAM the system can identify. If the RAM has bigger address number, system won't be able to identify them. If the RAM size is less than 2<sup>32</sup> bytes, the rest of the address number just doesn't exist in the RAM. So, for example, in an exact 2GB RAM, the biggest address number is 0x7FFFFFFF. Any address number after this simply doesn't exist in the RAM even though the system would be able to identify more address.

source:https://www.reddit.com/r/learnprogramming/comments/yen5h9/why_would_a_computer_ever_have_less_ram_than_the/

* * *

## Ampere Architectures - supported by nvidia isaac ros (higher are also supported)

Ampere is the codename for a graphics processing unit (GPU) microarchitecture developed by Nvidia as the successor to both the Volta and Turing architectures. It was officially announced on May 14, 2020, and is named after French mathematician and physicist André-Marie Ampère.

Nvidia announced the Ampere architecture GeForce 30 series consumer GPUs at a GeForce Special Event on September 1, 2020. Nvidia announced the A100 80 GB GPU at SC20 on November 16, 2020. Mobile RTX graphics cards and the RTX 3060 based on the Ampere architecture were revealed on January 12, 2021.

source: [https://en.wikipedia.org/wiki/Ampere_(microarchitecture)](https://en.wikipedia.org/wiki/Ampere_%28microarchitecture%29 "https://en.wikipedia.org/wiki/Ampere_(microarchitecture)")

&nbsp;