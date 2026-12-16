## PROGRESS LOG

### (1) Date: 17/12/2026

Added the interrupt fault warning system. Currently, it repeatedly trasnmits the warning whenever the button is pressed. Although the LED stays on, the fault should be a one time occurence unless the microcontroller is restarted.

Challenge Faced: I forgot to check the box to enable interrupts in STMCubeMX, leading to some undesireble debugging sessions.

![](images/fault_detection.png)