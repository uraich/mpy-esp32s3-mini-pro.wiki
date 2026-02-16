## Introduction
The esp32s3 mini pro features a 128x128 color display controlled by a [st7789 display controller](https://www.buydisplay.com/download/ic/ST7789.pdf). As mentioned earlier, the firmware image uses the [gc9a01c driver](https://russhughes.github.io/gc9a01_mpy/index.html#) to run the display. This display driver is written in C with a Python interface, integrated into MicroPython. In addition to the driver a configuration module [tft_config.py](https://github.com/wemos/micropython/blob/master/ports/esp32/boards/LOLIN_S3_MINI_PRO/modules/tft_config.py) is provided, configuring the driver for use with the tft display on the esp32s3 mini pro.

WeMos also provides a test program (described below), which exercises all the peripherals and which makes use of the gc9a01c driver. 

<img width="629" height="282" alt="image" src="https://github.com/user-attachments/assets/62e41f57-fafd-49a0-a3ee-e0ff327d33ec" />


In its [documentation of the esp32s3 mini pro board](https://www.wemos.cc/en/latest/s3/s3_mini_pro.html)  WeMos proposes [github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main) as examples on how to run the board and in fact there are 4 programs that make use of the display:
* pixelsnake
* tic-tac-toe
* tic-tac-toe_multiplayer
* weather

Unfortunately these programs do __not__ use the built-in driver but provide a pure Python [st7789py driver](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/blob/main/pixelsnake/st7789py.py). You can find the same driver with added methods for circle drawing [here](https://github.com/jetannenbaum/st7789py/tree/main). The st7789py driver included in this repository has been further extended in order to be able to run example programs distributed with the [ssd1351 driver](https://github.com/rdagger/micropython-ssd1351).
Also these programs use a `tft_config.py`module to configure the (st7789py) driver. Since the configuration file has the same name as the one installed in firmware incompatibility issues are pre-programmed: Without uploading the st7789py driver and the st7789py version of tft_config.py pixelsnake and tic-tac-toe will not work, but when these files are uploaded the WeMos demo will not work any longer. This conflict can easily be avoided by renaming `tft_config.py` for the st7789py driver to `st7789_config.py`
  
## Example programs for the ga9a01 driver
As explained earlier, the gc9a01 driver is written in C and must be compiled into the MicroPython firmware, which has been done in the firmware image flashed onto the esp32s3 mini pro.
In the [gc9a01 driver sources](https://github.com/russhughes/gc9a01_mpy) you will find a bunch of examples programs, which must be slightly adapted to fit the requirements of the esp32s3 mini pro. This has been done on the examples in this repository. Since the driver is already part of the system image, as are the necessary fonts and the `tftconfig.py` configuration program for the display on the esp32s3 mini pro, the example programs should run as they are. Simple load them into `thonny` and execute them.

### hello_world.py 
This program simply prints some text in different fonts and different colors. Start with this program as it is very easy to understand.
```
import gc9a01
import tft_config
from time import sleep
import vga1_8x16 as font_8x16
import vga1_8x8 as font_8x8
import vga2_16x16 as font_16x16

tft = tft_config.config()

tft.init()
tft.offset(2,1)  #offset for 0.85  GC9107 
# clear the display
tft.fill(gc9a01.BLACK)
```
First the driver and its configuration module are imported. Then we import the fonts to be used by the program. After that the driver is initialized. `tft.offset(2,1)` offsets pixel drawing by 2 pixels in x and 2 pixel in y. If you do not call this, you will see that the display is not entirely erased when filling it with black pixel values.
Once the driver is initialized we can use it for drawing.
```
    display.text(font_8x16,'Hello World!', 0, 0, gc9a01.color565(255, 255, 0), gc9a01.BLACK)
```
draws _Hello World!_ onto the display, using the vga1_8x16 font. The position is 0,0 and the color is yellow, while the background color of the text is black. The esp32s3 mini pro display uses 565 color coding, meaning that a pixel is described by a 16 bit word, where 5 bits are used for red, 6 bits for green and another 5 bits for blue. Since the combination of red and green gives us yellow, the text is printed in yellow. The basic colors are already defined in the driver (see gc9a01.h) and we could also have written `gc9a01.YELLOW` instead.

### hello.py
This program also prints text (the string "Hello!") but uses a single bold font. It prints the text onto random positions and in random foreground and background colors. After 64 prints, a screen rotation by 90° is performed. This is done for a 4 possible rotations. The gc9a01 driver offers 8 possible rotations. For the remaining 4 rotations the text is mirrored.

### bitmap.py
Here four different pacman bitmaps are created and moved across the screen. The bitmaps are used to animate the pacmans.

### lines.py
As the name indicates, this program demonstrates line drawing

### fonts.py
Prints most of the ascii characters in fonts of different sizes

### hershey.py
Demonstrates the use of vector fonts for text drawing.

### rotations.py
As already mentioned in the description of the `hello.py` program, the gc9a01 driver provides 8 different rotations. This program demonstrates the use of all of them. 

### pinball.py
This is a little pinball game. In order to activate the flippers we need 2 switches. I use the left and the right push button on the esp32s3 mini pro. The corresponding definition is found in `tft_buttons.py`, which must be uploaded to flash before running this program. 

### _s3_mini_pro_test
This is a program supplied be WeMos, which is part of the installed MicroPython firmware. To run it, simply import it: `ìmport _s3_mini_pro_test`. The program exercises all available peripherals:
* the display
* the switches
* the rgb LED 
* the **I**fra **R**ed (IR) LED
* and the qmi8658c IMU.
It provides 3 display pages. The first page is shown when staring the program. For this page the accelerometer and gyroscope data are read from the qmi8658 and printed on the screen (see photo above). At the same time the LED is blinking in different colors.
I order to switch to the next page, press the right push button. This will start the IR test. You will need an IR receiver to see its functionality (I did not try this yet). Pressing the right button again will take you to the WiFi test, which prints the available WiFi networks in the neighborhood. To switch back to previous pages, press the left button.
 
## The st7789py driver
While the gc9a01 driver is written in C and compiled into the MicroPython firmware, the st7789py driver is a pure Python driver. This means that it can be added to the system when uploading it to the MicroPython file system. Personally I prefer to put all additional MicroPython modules into the /lib folder from where they can be imported. In order to avoid conflict between the two display drivers I renamed `tft_config.py` for the st7789py driver to `st7789_config.py`.
Prior to running the supplied example programs `st7789.py` and `st7789_config.py` must by uploaded. My hardware description file `hw_esp32s3_mini_pro.py` is also needed. Please have a look at `setup.sh` in the base directory of this repository. This is a shell script, which automates the upload procedure. In order to make the script work, `ampy`(**a**dafruit **m**icro **py**thon) must be installed. You can also use `mpremote` or `rshell` to accomplish this task or you can manually upload via `thonny`.
The examples using the st7789py driver have been ported from their ssd1351 (another display driver chip) versions found together with the [ssd1351 driver](https://github.com/rdagger/micropython-ssd1351) to the st7789py driver. In order to make most of the demos work, the st7789py driver had to be substantially extended. The st7789py driver in this repository is the extended version. 

### helloWorld.py
This is essentially the same program as `hello_world.py`for the gc9a01 driver. 

### graphicstest.py
Demonstrates the use of most of the graphics primitives the st7789py driver provides. 

### demo_bouncing_boxes.py
Shows a number of small, color filled rectangles bouncing across the screen.

### demo_colored_squares.py
The extended driver also includes a large number of named colors as class variables (you can easily find the names in the driver code). This program uses these color definitions to display a number of rectangles filled with these colors.

### demo_color_palette.py
Shows 64 circles filled with colors from the color palette, from red,yellow,green ... back to red.

### demo_color_wheel.py
This program is similar to demo_color_palette, showing all the colors of the color wheel in form of lines forming a circle.

### demo_half_circle.py
Draws half of a circle making use of pixel drawing only.

### demo_shapes.py
Draws different geometrical shapes. Since the driver supplied by [the original st7789 driver](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main) does not provide all the graphics primitives needed by this program, I extended the driver with the necessary functionality (drawing circles, ellipses, regular polygons, sprites ...). The extended driver is part of this repository.

### demo_images.py
In order to make this program work, the images must first be uploaded to the esp32s3 mini pro. The images folder contains all the needed images and a shell script automating the upload. The images are given as raw pixel files where each pixel color is defined as a rgb565 coded
color.

It might be desirable to be able to have a look at the image files, but there are no utilities, which can directly show this format. I therefore wrote 2 utility programs:
* showRawImage.py  : displays the raw images on the PC screen
* raw2bmp.py: converts the raw images to bitmap file format (xxx.raw becomes xxx.bpm), which can be handled by the standard image viewers.
I developed these programs with `jupyter notebook` and I left the notebooks in the repository, because they contain a few explanations in the markup language. 

### demo_sprite.py
Again the image (Python41x49.raw) must be uploaded before running this program. The shell script mentioned in demo_images.py includes the necessary file. In this program the MicroPython logo is moving across the screen and bounces off the display borders. 