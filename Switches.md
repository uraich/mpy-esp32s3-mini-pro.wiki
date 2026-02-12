## Introduction
The esp32s3 mini pro board features 4 switches, three on top of the board and one on its side. The one on the side is the reset switch and cannot be used by programs. On the top of the board 3 user programmable switches are available. hw_esp32s3_mini_pro.py again defines the GPIO pins used for reading the switches:
```
# user switches
USER_SWITCH_0     = const(0)
USER_SWITCH_47    = const(47)
USER_SWITCH_48    = const(48)
```