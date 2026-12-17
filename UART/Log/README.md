## PROGRESS LOG

### (1) Date: 17/12/2026

Added the interrupt fault warning system (ISR). Currently, it repeatedly transmits the warning whenever the button is pressed. Although the LED stays on, the fault should be a one time occurence unless the microcontroller is restarted.

Challenge Faced: I forgot to check the box to enable interrupts in STMCubeMX, leading to some undesireble debugging sessions.

Blue button pressed 5 times, transmitting message 5 times:
![](images/fault_detection.png)

### (2) Date 18/12/2026

Improved ISR, by removing the executing code from the interrupt callback. The callback should just be an event detector. Moreover, I have implemented the blinking LED loop when a fault occurs. The code was recycled from my LED_BLINK project (my 1st project).

Multiple button presses will never trigger more than one warning message now.

Challenge Faced: Something to note while I was debugging is that the ISR executes even after the first button press. This can be seen in the image below, where I added a breakpoint at the EXTI callback line, which shows that the code executes after the second button press:
![](images/ISR_callback_breakpoint.png)
For this project, it should be unecessary to design a system that explicitly turns off ISR detection after the first button press, but it is something to keep in mind for future projects.
