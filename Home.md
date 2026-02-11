# Welcome to the mpy-esp32s3-mini-pro wiki!

## Introduction
These wiki pages describe the MicroPython interpreter installed on the WeMos esp32s3 mini pro. After that, you will find pages explaining each of the programs used to exercise the different peripherals installed on the board.

To start off, WeMos provides a documentation page at [www.wemos.cc/en/latest/s3/s3_mini_pro.html](https://www.wemos.cc/en/latest/s3/s3_mini_pro.html)

When you receive the WeMos esp32s3 mini pro board, you will find a Micropython interpreter already installed on the esp32 flash. To start playing on the board, all you need is a USB type C cable and a PC with a serial terminal emulator like minicom, or better, thonny installed on it.
Running thonny with the esp32s3 mini pro connected to your PC, this is what you will see:
<img width="1199" height="758" alt="image" src="https://github.com/user-attachments/assets/e0b4ad26-c73d-4ef7-99ea-4f161963a462" />
The MicroPython version is 1.24, which at the time of writing these Wiki pages, is ~2 years old. The current github version is 1.28.
Typing `help('modules') will show us all the Python modules installed on the interpreter:
<img width="1181" height="897" alt="image" src="https://github.com/user-attachments/assets/58f63f84-6e77-4015-b36a-e12b7ca14d32" />
Looking for drivers for the esp32s3 mini pro peripherals we find:
* qmi8658: the driver for the qmi8658 IMU. I could not find any documentation for this driver, but you can get the sources at
[github.com/wemos/micropython-lib/tree/master/micropython/drivers/imu/qmi8658](https://github.com/wemos/micropython-lib/tree/master/micropython/drivers/imu/qmi8658)
* plenty of fonts (vga1_xxx, vga2_xxx, italicc,romanc ...) **but no st7789 driver!**
You can get the driver at [github.com/jetannenbaum/st7789py](https://github.com/jetannenbaum/st7789py)
The same driver, without methods to plot circles, can be found at [github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main/pixelsnake](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main/pixelsnake)
* the `s2minipro` module contains the pin assignments for the different peripherals as well as a few helper functions. The sources can be found in the pixelsnake repository mentioned above.