## Introduction
The esp32s3 mini pro features a 128x128 color display controlled by a [st7789 display controller](https://www.buydisplay.com/download/ic/ST7789.pdf). As mentioned earlier, I could not find the st7789 driver installed on flash. WeMos proposes [github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main](https://github.com/CsErik2001/Lolin-S3-Mini-Pro/tree/main) as examples on how to run the board and in fact there are 2 programs that make use of the display:
* pixelsnake
* tic-tac-toe
I uploaded `boot_icon.py` as well as `st7789py.py` from pixelsnake to the esp32 file system. The other files (`s3minipro.py`, `tft_config.py` and `vga1_8x16` are already available in the micropython image. When trying to run main.py I see some red light coming from the LED, but the display stays black.

I also tried to run tic-tac-toe but there I only see:

<img width="454" height="204" alt="image" src="https://github.com/user-attachments/assets/5cb656a6-166c-49d2-8606-0d33ae5e046d" />

Not very convincing!