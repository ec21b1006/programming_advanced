# FSM

Think of a **Finite State Machine (FSM)** as a "logical map" for your code. Instead of writing a long list of `if-else` statements that try to handle every possible scenario at once, an FSM forces the system to be in exactly **one** specific "mode" (state) at a time.

In STM32 and embedded programming, where you are often managing hardware timing and user inputs simultaneously, FSMs are the gold standard for keeping code clean and predictable.

### Common Applications in STM32

You likely encounter FSMs every day without realizing it. Here are a few places they are used in microcontroller projects:

- **Communication Protocols:** Implementing a UART or I2C parser. The "state" might be *Waiting for Start Bit* -> *Receiving Data Byte* -> *Waiting for Stop Bit*.
    
- **Button Handling:** Managing a single button to detect a "Single Click," "Double Click," or "Long Press." The FSM tracks how much time has passed since the last press.
    
- **Motor Control:** A motor might have states like `IDLE`, `ACCELERATING`, `RUNNING`, `DECELERATING`, and `FAULT`. You wouldn't want to jump from `RUNNING` to `ACCELERATING` without going through the proper logic.
    
- **User Interfaces:** Navigating through menus on an OLED screen. Each screen is a state, and button presses are "events" that trigger transitions between them.
    
- **Bootloaders:** Handling firmware updates where the system must move through `CHECK_INTEGRITY` -> `ERASE_FLASH` -> `WRITE_DATA` -> `VERIFY`.
    

* * *

### Why do we use it? (The "Pain Points" it solves)

If you don't use an FSM, your code often becomes a "spaghetti" of flags (e.g., `isButtonPressed`, `isDataReady`, `isMotorMoving`). Eventually, you get a bug where the motor starts spinning while the data isn't ready because you forgot one `if` condition.

1\. Predictability and Reliability

Since the system can only be in one state, you don't have to worry about "impossible" combinations of events. If your STM32 is in the FAULT state, you can hard-code it so that it cannot transition to RUNNING until a RESET event occurs.

2\. Non-Blocking Execution

One of the biggest benefits in STM32 programming is avoiding HAL_Delay().

- **Without FSM:** You use `delay(5000)` to wait for a sensor. The entire CPU stops for 5 seconds.
    
- **With FSM:** You set a "Timer" state. The CPU checks if 5 seconds have passed; if not, it exits the function and goes to handle other tasks (like blinking an LED or checking UART). This makes your code feel "multitasked" even without an Operating System (RTOS).
    

3\. Easier Debugging

When your code crashes, you can simply check the value of your currentState variable. Knowing that the system died while in the TRANSMITTING_DATA state immediately narrows down where the bug is.

* * *

### What it looks like in C

In STM32 development, we almost always implement this using an `enum` for the states and a `switch-case` block inside the main loop:

C

```
typedef enum {
    STATE_IDLE,
    STATE_PROCESSING,
    STATE_ERROR
} SystemState_t;

SystemState_t currentState = STATE_IDLE;

void loop() {
    switch (currentState) {
        case STATE_IDLE:
            if (sensor_triggered()) {
                currentState = STATE_PROCESSING;
            }
            break;

        case STATE_PROCESSING:
            do_work();
            if (work_done) currentState = STATE_IDLE;
            if (error_detected) currentState = STATE_ERROR;
            break;

        case STATE_ERROR:
            handle_error();
            break;
    }
}
```