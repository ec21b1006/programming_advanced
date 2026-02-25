# Hardware changes vs software changes

How hardware affects the software to change. For example if i replaced the LAN IC or RAM IC then what things shall be changes in the software(any changes in bsp, middleware, etc.)

## GEMINI response

### 1\. Changing the RAM IC (Medium Effort)

If you move from one RAM chip to another (e.g., changing an external SDRAM or SRAM), your application logic remains 100% the same, but your **system initialization** changes.

- **Linker Script (`.ld` file):** You must update the memory map. If the new RAM has a different size or start address, you have to tell the compiler where the new "Heap" or "Data" sections live.
    
- **Memory Controller (FMC/FSMC):** This is the biggest change. You must update the timing parameters (CAS latency, refresh rate, etc.) in your initialization code to match the new IC's datasheet.
    
- **FreeRTOS Impact:** Zero. FreeRTOS just sees "available memory." As long as the startup code initializes the RAM before the RTOS scheduler starts, FreeRTOS won't know the difference.
    

### 2\. Changing the LAN IC (High Effort)

This is usually a much more complex migration because it involves both hardware timing and software "stacks" (like LwIP).

- **The PHY Driver:** If you only change the PHY (the chip that handles the physical cable) but keep the same interface (like RMII), you only need to update the **PHY-specific registers** (address, speed detection, etc.) in your driver.
    
- **The MAC/Controller:** If you change from an internal MAC (built into the STM32) to an external SPI-based Ethernet controller (like a W5500), you have to rewrite the entire **Network Interface Layer** (`ethernetif.c`).
    
- **Middleware (LwIP):** You will need to "re-port" your TCP/IP stack to the new driver. This involves mapping the new chip's "Receive" and "Transmit" functions to the stack’s requirements.
    

* * *

### What actually handles it?

It is a common misconception that FreeRTOS handles this. In reality, it falls into three categories:

| **Component** | **Role** | **Changes?** |
| --- | --- | --- |
| **FreeRTOS Kernel** | Manages tasks and CPU time. | **No changes.** |
| **BSP / HAL** | Handles specific pins, clocks, and IC registers. | **Major changes.** You must update the configuration. |
| **Middleware (LwIP/FATFS)** | Higher-level logic (TCP/IP or File System). | **Configuration changes.** You must point it to the new driver. |

### Summary of the "Porting" Effort

If you have used a well-structured **Hardware Abstraction Layer (HAL)**, you only change the code in the "Low-Level Drivers" folder. Your `main.c` and your FreeRTOS tasks (the "Business Logic") remain untouched. If your code is "Spaghetti" (hardware calls mixed with logic), you will have to rewrite a large portion of the application.