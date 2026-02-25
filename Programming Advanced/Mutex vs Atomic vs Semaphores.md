# Mutex vs Atomic vs Semaphores

## Mutex vs atomic data types 

whoever has mutex can read/write the data others will be on hold. Used where multiple things are accessing the data.  
Mutex gives more overhead compared to atomic

Locks actually suspend thread execution, freeing up cpu resources for other tasks, but incurring in obvious context-switching overhead when stopping/restarting the thread. On the contrary, threads attempting atomic operations don't wait and keep trying until success (so-called busy-waiting), so they don't incur in context-switching overhead, but neither free up cpu resources.(from stackoverflow)

&nbsp;