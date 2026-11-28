## UART (Universal Asynchronous Receiver Transmitter)

### Function:
This project serves as an introduction to UART which basically transmit information from the micrcontroller and sends it to the laptop via a display window (putty).

---
---

### Special Configurations:

### User Labels
(21)-PC13-ANTI_TAMP: BLUE_BUTTON,\
(2)-PA5: GREEN_LED,

---
### USART
Mode: Asynchronous

#### NVIC
USART2 global interrupt: (enabled)

---
---

## Notes & Pictures
Putty is used to continuosly receive text data over a UART/serial connection between laptop and the microcontroller. This can be seen in the image below:

![](images/putty_display.png)


For UART, it is crucial to use the correct parameters (baud rate, serial line) in Putty to ensure that data is being sent correctly as the right timings and location.

The configurations settings for Putty can be found in the parameter settings inside STM32CubeMX .ioc file as shown below:

![](images/parameter_settings.png)

\
The serial line can be found through device manager > ports as seen below. (Note: The micrcontroller must be plugged into the laptop first)

![](images/serial_port.png)

\
Thus, the Putty configurations are shown as shown:

![](images/putty_configurations.png)