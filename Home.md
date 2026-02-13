# Welcome to the mpy-esp32s3-mini-pro wiki!

## Introduction
These wiki pages describe the MicroPython interpreter installed on the WeMos esp32s3 mini pro. After that, you will find pages explaining each of the programs used to exercise the different peripherals installed on the board.

To start off, WeMos provides a documentation page at [www.wemos.cc/en/latest/s3/s3_mini_pro.html](https://www.wemos.cc/en/latest/s3/s3_mini_pro.html). It is particularly useful that, in these docs, you find the [circuit diagrams](https://www.wemos.cc/en/latest/_static/files/sch_s3_mini_pro_v1.0.0.pdf) for the board. 

When you receive the WeMos esp32s3 mini pro board, you will find a Micropython interpreter already installed on the esp32 flash. To start playing on the board, all you need is a USB type C cable and a PC with a serial terminal emulator like minicom, or better, thonny installed on it.

You can find thonny for Linux (which I prefer) or Windows. After installing it, click the __tools menu__ and select __options__. Now you can select the MicroPython interpreter and the serial port to be used for communication with the PC. Have a look at the view menu. I have selected: 
* Assistant
* Files
* Object Inspector
* Shell 
* and sometimes Plotter

You are ready to go!

<img width="631" height="640" alt="image" src="https://github.com/user-attachments/assets/5c8af14d-e7af-4c49-a354-c55e7f3524e9" />

Running thonny with the esp32s3 mini pro connected to your PC, this is what you will see:
<img width="1199" height="758" alt="image" src="https://github.com/user-attachments/assets/e0b4ad26-c73d-4ef7-99ea-4f161963a462" />
The MicroPython version is 1.24, which at the time of writing these Wiki pages, is ~2 years old. The current github version is 1.28.
Typing `help('modules') will show us all the Python modules installed on the interpreter:
<img width="1181" height="897" alt="image" src="https://github.com/user-attachments/assets/58f63f84-6e77-4015-b36a-e12b7ca14d32" />
Looking for drivers for the esp32s3 mini pro peripherals we find:
* qmi8658: the driver for the qmi8658 IMU. I could not find any documentation for this driver, but you can get the sources at
[github.com/wemos/micropython-lib/tree/master/micropython/drivers/imu/qmi8658](https://github.com/wemos/micropython-lib/tree/master/micropython/drivers/imu/qmi8658)
* plenty of fonts (vga1_xxx, vga2_xxx, italicc,romanc ...) **but no st7789 driver!**
Well, after quite a bit of research, I found that it is the [gc9a01c driver](https://russhughes.github.io/gc9a01_mpy/index.html), which is part of the MicroPython image. There is also a module named `tft_config.py`, which configures the gc9a01 driver for the esp32s3 mini pro board. The driver sources are found [here](https://github.com/russhughes/gc9a01_mpy.git). The gc9a01 driver is written in C with a Python interface.
More about the display and its drivers is found in the display section of this Wiki.