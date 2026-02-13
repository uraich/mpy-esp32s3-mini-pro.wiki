## Introduction
The esp32s3 mini pro features a 128x128 color display controlled by a [st7789 display controller](https://www.buydisplay.com/download/ic/ST7789.pdf). As mentioned earlier, the firmware image uses the [gc9a01c driver](https://russhughes.github.io/gc9a01_mpy/index.html#) to run the display. This display driver is written in C with a Python interface, integrated into MicroPython. In addition to the driver a configuration module [tft_config.py](https://github.com/wemos/micropython/blob/master/ports/esp32/boards/LOLIN_S3_MINI_PRO/modules/tft_config.py) is provided, configuring the driver for use with the tft display on the esp32s3 mini pro.

WeMos also provides a test program (described below), which exercises all the peripherals and which makes use of the gc9a01c driver. 

<img width="629" height="282" alt="image" src="https://github.com/user-attachments/assets/62e41f57-fafd-49a0-a3ee-e0ff327d33ec" />


In its [documentation of the esp32s3 mini pro board](https://www.wemos.cc/en/latest/s3/s3_mini_pro.html)  WeMos proposes [github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main) as examples on how to run the board and in fact there are 4 programs that make use of the display:
* pixelsnake
* tic-tac-toe
* tic-tac-toe_multiplayer
* weather

Unfortunately these programs do __not__ use the built-in driver but provide a pure Python [st7789py driver](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/blob/main/pixelsnake/st7789py.py). You can find the same driver with added methods for circle drawing [here](https://github.com/jetannenbaum/st7789py/tree/main).
Also these programs use a `tft_config.py`module to configure the (st7789py) driver. Since the configuration file has the same name as the one installed in firmware incompatibility issues are pre-programmed: Without uploading the st7789py driver and the st7789py version of tft_config.py pixelsnake and tic-tac-toe will not work, but when these files are uploaded the WeMos demo will not work any longer. This conflict can easily be avoided by renaming `tft_config.py` for the st7789py driver to `st7789_config.py`  
