# AMP vs SMP

## SMP

<img src="../_resources/333c32d365ff295225b1f01b843b26a4.png" alt="333c32d365ff295225b1f01b843b26a4.png" width="498" height="423" class="jop-noMdConv">

## AMP

<img src="../_resources/c26995419956b2f1be090230d0e040c5.png" alt="c26995419956b2f1be090230d0e040c5.png" width="496" height="571">

## Hypervisors

### The Two Main Types of Hypervisors

Hypervisors are categorized into two types based on where they run:

**1\. Type 1 Hypervisor (Bare Metal)**

- **What it is:** The hypervisor is installed directly on the physical hardware, sitting *below* all operating systems.
    
- **Purpose:** Ideal for servers, data centers, and embedded systems where performance, security, and stability are critical.
    
- **Advantages:** Excellent performance because it communicates directly with the hardware. High security due to the small attack surface.
    
- **Real-World Examples:**
    
    - **VMware ESXi**
        
    - **Microsoft Hyper-V** (in its server role)
        
    - **Xen** (often used in cloud computing)
        

**2\. Type 2 Hypervisor (Hosted)**

- **What it is:** The hypervisor runs as a standard application *within* a conventional operating system (the **Host OS**).
    
- **Purpose:** Primarily used on personal computers for development, testing, or running applications incompatible with the host OS.
    
- **Advantages:** Easy to install and manage, as it's just another application.
    
- **Real-World Examples:**
    
    - **VMware Workstation**
        
    - **Oracle VirtualBox**
        
    - **Parallels Desktop** (for Mac)
        

### Core Function of a Hypervisor

The hypervisor manages the illusion of isolation for each VM by performing three main tasks:

1.  **Isolation:** Ensures that if one Guest OS crashes, it doesn't affect any of the others.
    
2.  **Resource Allocation:** Manages and arbitrates access to the shared physical resources (giving VM A 4 CPU cores and VM B 2 CPU cores, for instance).
    
3.  **Instruction Translation:** Handles privileged (sensitive) CPU instructions. When a Guest OS tries to do something privileged (like accessing a hardware register), the hypervisor intercepts the command, validates it, and executes the actual hardware interaction, then returns the result to the Guest OS.
    

&nbsp;