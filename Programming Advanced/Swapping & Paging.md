# Swapping & Paging

## Are Paging and swapping in linux same in modern systems

Because modern Linux implements paging, but the disk space used for this is called "swap space," and the action of moving memory to and from this space is often described with the term "swapping," the two terms became interchangeable in common usage within the Linux community.

### Swappiness Value

it is a number between 0 and 100 (or 0-200 in kernel versions 5.8 and later) that indicates the kernel's preference for using [swap space](https://www.google.com/search?sca_esv=7e7ead78d89c5fa2&cs=1&q=swap+space&sa=X&ved=2ahUKEwjd-vT0_raPAxVBRWcHHZw1LjAQxccNegQIAxAB&mstk=AUtExfAx2Ot75ARZAWOhn6SpNTD3wHSnDCZUWL3he9Q1s5n_odQLvgLxyVI7pPpoA_yK0vrZgEsNxziBBUKDMx4EedWqXJA_D5SmRsFUGrLGaFyHpX9Ay13MpcPRDIxU7J-dOyXWusu7Ehlag9fjNSxLwyHIX-wdZF-hYM-HgCB_r3FNTm1o3ge5TqSdoO1LHBrA0wng&csui=3) versus RAM for file system [cache](https://www.google.com/search?sca_esv=7e7ead78d89c5fa2&cs=1&q=cache&sa=X&ved=2ahUKEwjd-vT0_raPAxVBRWcHHZw1LjAQxccNegQIAxAC&mstk=AUtExfAx2Ot75ARZAWOhn6SpNTD3wHSnDCZUWL3he9Q1s5n_odQLvgLxyVI7pPpoA_yK0vrZgEsNxziBBUKDMx4EedWqXJA_D5SmRsFUGrLGaFyHpX9Ay13MpcPRDIxU7J-dOyXWusu7Ehlag9fjNSxLwyHIX-wdZF-hYM-HgCB_r3FNTm1o3ge5TqSdoO1LHBrA0wng&csui=3). A higher swappiness value (e.g., 60) means the system will more aggressively move data from RAM to the swap file, while a lower value (closer to 0) makes the system more reluctant to use swap and instead favors keeping data in RAM for the file cache.

How Swappiness Works

- **Prioritizing Swap:**
    
    When swappiness is high, the kernel will move less-used "anonymous memory pages" (like process memory) to the swap file on disk to free up RAM.
    
- **Prioritizing File Cache:**
    
    When swappiness is low, the kernel will prioritize keeping data in the file cache in RAM, and it will only swap out anonymous memory pages when absolutely necessary.
    

| Feature | Paging | Swapping |
| --- | --- | --- |
| Definition | A memory management scheme that eliminates the need for contiguous allocation of physical memory. | The process of moving entire processes between main memory and disk storage to manage memory usage. |
| Memory Management | Divides the process's memory into fixed-size pages. | Moves entire processes to and from disk (swap space) as needed. |
| Size | Pages are typically smaller than the entire process. sizes are usually fixed (e.g., 4KB). | Swapping involves entire processes, which can be much larger than a single page. |
| Fragmentation | Eliminates external fragmentation; internal fragmentation may occur. | Can lead to significant overhead if many processes are swapped in and out. |
| Performance | Generally more efficient since only the needed pages are loaded into memory. | Can cause performance degradation due to the overhead of moving large processes to and from disk. |
| Access Time | Faster access to memory, as only needed pages are loaded. | Slower access time since accessing swapped processes requires reading from disk. |
| Implementation | Uses page tables to keep track of pages and their locations. | Typically involves a swap space on disk and a swapping algorithm to decide which processes to swap. |
| Use Case | Commonly used in <ins>virtual memory</ins> systems to manage memory efficiently. | Useful for handling situations where memory is fully utilized and additional processes need to be executed. |