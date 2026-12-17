## UART (Universal Asynchronous Receiver Transmitter) 

### Status:
*IN PROGRESS*

### Function:
This serves as an intermediate challenge that combines past knowledge and applies UART. The program functions to control the green LED (PA5) by accepting specific user input through putty. At the same, the program also checks when the blue button has been pressed, and if so, transmits a display warning in putty while making the LED blink. In this fault state, no other user input may be accepted unlesss the microcontroller is reset.

### Constraints:
- The user input must be parsed and handled to prevent invalid syntax that could cause errors.
- The interface should be user friendly, allowing the user to see real time typed input and backspace input.

---
---

### Flowchart:
```mermaid
flowchart TD
    A([Start]) --> B[Initialize Hardware & UART]
    B --> C{Blue Button Pressed?}
    
    C -- Yes --> D[Transmit Warning to PuTTY]
    D --> E[Blink Green LED PA5]
    E --> F{Microcontroller Reset?}
    F -- No --> E
    F -- Yes --> B

    C -- No --> G{UART Data Received?}
    G -- No --> C
    G -- Yes --> H[Echo Character / Handle Backspace]
    H --> I{Enter Key Pressed?}
    I -- No --> C
    I -- Yes --> J[Parse Command & Update PA5 LED]
    J --> C
```


### Special Configurations:

### User Labels
(21)-PC13-ANTI_TAMP: BLUE_BUTTON,\
(2)-PA5: Green_LED

---
### USART
Mode: Asynchronous

#### NVIC
USART2 global interrupt: (enabled)\
EXTI line[15:10] interrupts: (enabled)

---
---

## Notes & Pictures

For UART, it is crucial to use the correct parameters (baud rate, serial line) in Putty to ensure that data is being sent correctly as the right timings and location.

The configurations settings for Putty can be found in the parameter settings inside STM32CubeMX .ioc file as shown below:

![](images/parameter_settings.png)

\
The serial line can be found through device manager > ports as seen below. (Note: The microcontroller must be plugged into the laptop first)

![](images/serial_port.png)

\
Thus, the Putty configurations are shown as shown:

![](images/putty_configurations.png)