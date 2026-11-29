### ABOUT:

This program is used to receive a string of data from the user (through keyboard inputs) by the microcontroller. That set of data is then sent back to the serial connection and displayed through putty.

This program introduced how to use specific HAl functions that allows the receiving, followed by the transmission of data. While this was aimed for the receiving side, a display of the data transmitted was necessary to allow for evidence that the data was correctly being handled.

### Notes & Pictures:

The interrupt occurs only after the specified number of characters has been entered, followed by the actual tranmitting back of data. In short, typing in putty display less that (n-1) times will display nothing, after which the data is transmitted and displayed on putty on the (n) times as shown below:

![](images/putty_display.png)
