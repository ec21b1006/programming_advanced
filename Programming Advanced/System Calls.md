# System Calls

A system call is a programmatic way in which a computer program requests a service from the kernel of the operating system on which it is executed.

System Calls are,

- A way for programs to interact with the operating system.
- Provide the services of the operating system to the user programs.
- Only entry points into the kernel and are executed in kernel mode.

- A system call can be written in high-level languages like C or C++ or Pascal or in assembly language.
- A system call is initiated by the program executing a specific instruction, which triggers a switch to kernel mode, allowing the program to request a service from the OS. The OS then handles the request, performs the necessary operations and returns the result back to the program.
- Without system calls, each program would need to implement its methods for accessing hardware and system services, leading to inconsistent and error-prone behavior.

## ****Services Provided by System Calls****

- Process Creation and Management
- Main Memory Management
- File Access, Directory and File System Management
- ****Process Control:**** end, abort, create, terminate, allocate and free memory.
- ****File Management:**** create, open, close, delete, read files, etc.
- ****Device Management****
- ****Information Maintenance & Communication****
- Protection, Networking, etc.

List of them are mentioned on this website: https://filippo.io/linux-syscall-table/

## System call examples

### `int 0x80` as a system call mechanism

- **What it does:**
    
    The `int 0x80` instruction generates a software interrupt, a hardware signal that temporarily suspends the current program's execution.
    
- **Purpose:**
    
    This interrupt is used to request a service from the operating system's kernel, a process known as a system call.
    
- **Control transfer:**
    
    When `int 0x80` is executed, the program's control is transferred from user space (the program's environment) to kernel space, where the operating system can securely handle the request.
    
- **Historical context:**
    
    This method was common in early 32-bit Linux systems and has since been superseded by newer system call mechanisms in modern architectures.
    

Starting execution addresses (for programs)

- **Linker-defined addresses:**
    
    The specific starting address for a program's execution is not a fixed value but is determined by the linker.
    
- **Example:**
    
    In 32-bit Linux, the typical starting virtual address for an Executable and Linkable Format (ELF) program was often around `0x08048000`.
    
- **Position-independent code:**
    
    In modern systems, [position-independent executables (PIEs)](https://www.google.com/search?cs=1&sca_esv=2b30a2d6adf9d914&q=position-independent+executables+%28PIEs%29&sa=X&ved=2ahUKEwibjuK_hLePAxUZSmwGHcvjBuUQxccNegQIMxAB&mstk=AUtExfBj8Ya5yL4AJcNpApmL8CydU-DIUaKXTsfHqhkP-pH5379kVeR6OJ6Ppsv-gVHUHJnXGWZbcPu4g_EU-uwUSNayrcZylFmi-ODG2RvFSfU9MSYAYJvO2MdAIc795wUNPie-cCKht-kGkxv1kcLeHUhHNgehCJ50DUNuejn_O9noH98TUO-2KuCaP1ys4fDB0b-9&csui=3) are used, which can be loaded at any random starting point in memory. The program's code uses relative addressing, allowing it to function correctly regardless of its final loaded location.