## Introduction
The esp32s3 mini pro board features 4 switches, three on top of the board and one on its side. The one on the side is the reset switch and cannot be used by programs. On the top of the board 3 user programmable switches are available. hw_esp32s3_mini_pro.py again defines the GPIO pins used for reading the switches:
```
# user switches
USER_SWITCH_0     = const(0)
USER_SWITCH_47    = const(47)
USER_SWITCH_48    = const(48)
```
## Reading the switches
The simplest way to read the switches is to define the corresponding GPIO pins as input with a pull-up resistor, and then read the switch state in polling mode (e.g. read them every 100 ms). The button states are printed. This is how `pb_state.py` works.
A little more evolved is `pb_state_change.py`, which reads the initial button states and keeps them. Again the switches are read in polling mode, every 100ms. However, in this program, only a state change is reported (the new button states are different from the previous ones).

<img width="264" height="315" alt="image" src="https://github.com/user-attachments/assets/0388da0f-10bd-4cff-97c1-f8551ff28c2a" />


## Combining switch reading and LED
In `switchesAndLED.py`, switch reading and LED control are combined. In this program we use the [signal class](https://docs.micropython.org/en/latest/library/machine.Signal.html), which allows to define, if the signal read from the switches is active low or high. When using the Pin class, a zero value is returned when the switch is closed and a one, when the switch is open. With _Signal_ we can tell the system that our switches produce active low signals, and we get a one, when the switch is closed (which seems more logical).
Pushing a button with this program, the corresponding color component is activated on the rgb LED. Left button: red, middle button: green, right button blue. Pressing several buttons at the same time is also allowed and produces mixed colors: yellow, magenta and cyan, or white if all buttons are pressed simultaneously.
`switchesAndLED.py` is therefore a combination of `pb_state_change.py` and `ws2812_basic_colors.py`.

## Reading the switches using interrupts
`pb_interrupt.py` demonstrates, how to read the switches using interrupts. We look for high-to-low transitions of the switch signal, to trigger an interrupt handler. The handler's src parameter tells us, which of the 3 switches has caused the interrupt. In order to debounce the switches, we start a one shot timer with a period of 20 ms. During this time any further transitions from high to low are neglected.  