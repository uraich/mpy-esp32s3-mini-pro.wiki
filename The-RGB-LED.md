## Introduction
The esp32s3 mini pro board features a ws2812b rgb LED. This type of supported by the [NeoPixel driver](https://docs.micropython.org/en/latest/esp32/quickref.html#pins-and-gpio). For information all information on how to handle esp32 peripherals please check out the [MicroPython documentation](https://docs.micropython.org/en/latest) and in particular the section on the [esp32](https://docs.micropython.org/en/latest/esp32/quickref.html).

## The hardware description file
While WeMos provides their own hardware description file named [s2minipro.py](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/blob/main/pixelsnake/s3minipro.py) I prefer to use my own. The reason is that I use similar files for other boards and I want to be consistent with these files. In my case the files are named `hw_name_of_the_board` and for the esp32s3 mini pro the name is therefore `hw_esp32s3_mini_pro.py`. You can find it in the base folder of this repository.

Before running any of the demo programs this hardware definition file must be installed on the esp32. In my case, I upload all supplementary python modules to the /lib directory. I have written a shell scripts (`setup.sh`) that create the /lib directory, if it does not exist already, and upload modules into it. Similarly fonts, html files, images ... can be uploaded. These scripts depend on the program __ampy__ to be installed on the PC.  
As an alternative, you can use rshell of mpremote or read the file from the PC and then save it to the esp32 using thonny. With thonny you can also create folders on the esp32, or delete files from the esp32 file system. Here you see, the layout of my esp32 file system as seen by thonny. Please note that `hw_esp32s3_mini_pro.py` has been uploaded.

<img width="392" height="591" alt="image" src="https://github.com/user-attachments/assets/ea0be13f-e3e3-4a54-b35a-2b28785f238a" />

## Blinking the LED
For all micro-controller users, one of the first programs to be developed is the ubiquitous blinking LED program and we will make no exception. As can be seen from the circuit diagram, the ws2812 LED uses 2 GPIO pins:
* GPIO 7 to control power to the LED
* GPIO 8 as the data line of the ws2812
Here is the part in the hardware description file defining the ws2812 parameters:
```
from micropython import const

# neopixel
NEOPIXEL          = const(8)
NEOPIXEL_PWR      = const(7)
NO_OF_NEOPIXELS   = const(1)
INTENSITY         = const(0x1f)
GRB               = True
```
The NeoPixel driver can support a large number of chained neopixels and must be told the number of ws2812 to be used (1 in our case). The intensity of the r,g,b color components is defined by 8 bit values (0..255). Since the light intensity of these LEDs is extremely strong we limit this number to 0..0x1f, defined with INTENSITY. There are rgb LEDs (like ours) where the red and green color components are switched (GRB) we have another parameter to indicate this.

In the `ws2812_blink.py` code we first check if the hardware description file is available and emit an error message if not:
```
import sys
try:
    from hw_esp32s3_mini_pro import *
except:
    print("Please make sure hw_esp32s3_mini_pro.py has been uploaded to /lib")
    sys.exit()
```
After this, we switch power to the ws2812 on and we create an instance of the NeoPixel class named _led_.
In order to set a color on the LED a tuple with (g,r,b) values (note that **g**reen and **r**ed are switched) is written to led[0] (we have a single LED). Calling the write() method on the NeoPixel class sends the color components to the LED. 
With this explanation you should be able to understand the program.

## Using a timer to blink the LED
`ws2812_blink_timer.py` is another LED blink program. Instead of waiting a fixed amount of time, as it was done in the `ws2812_blink.py` code, we now use a timer to trigger the state change of the LED. In order to understand how timers can trigger interrupts and how to write interrupt service routines please check the [esp32 timer documentation](https://docs.micropython.org/en/latest/esp32/quickref.html#timers) in the MicroPython documentation.

## Clear the LED
Should the LED stay on for some reason, `clear_ws2812.py` will switch it off.

## Showing the basic colors
`ws2812_basic_colors.py` shows the basic colors:
* black (all color components are zero and the LED is switched off)
* red
* green
* blue
* yellow (red and green)
* magenta (red and blue)
* cyan (green and blue)
* white (all color components have the same non-zero intensity)

## Changing the light intensity
The `ws2812_intens.py` works in a similar way as the blink program. Only here we change the light intensity instead of switching the LED to full intensity and switching it off again.

## The rgb color wheel
`colorWheel.py` shows all the colors of the rainbow, starting from red to yellow, green, cyan, blue, magenta and back to red. Check the color components on the rgb color wheel to understand how the program works. There are 6 sectors on the wheel. In the first sector the red component stays at its maximum, the blue component stays at zero and the green component linearly increases from 0 to its maximum. In the second sector green stays at its maximum, blue is still zero and red decreases from its maximum down to zero. The other sectors work in a similar fashion.   
<img width="576" height="573" alt="image" src="https://github.com/user-attachments/assets/303a3d74-1dc6-498c-819f-6b782805f0e5" />

