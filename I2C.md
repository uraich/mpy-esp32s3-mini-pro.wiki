## Introduction
Quite a number of sensors use the [I2C protocol](https://www.ti.com/lit/an/sbaa565/sbaa565.pdf?ts=1770874975326&ref_url=https%253A%252F%252Fwww.google.com%252F). I2C is a protocol that uses 4 physical connections:
* Vcc
* GND
* SCL: a clock signal
* and SDA: the data signal

One the esp32s3 mini pro board we have a single I2C device: the qmi8658 **I**nertial **M**easurement **U**nit (IMU) providing an accelerometer measuring linear acceleration in x,y and z direction and a gyroscope measuring rotation speed around the 3 axis x,y,z.
In order to find out if we can access the sensor, we can look for the I2C address corresponding to the qmi8658 using a I2C scanner.

`hw_esp32s3_mini_pro.py`tells us the GPIO pin numbers used to control I2C:
```
# I2C
SCL               = const(11)
SDA               = const(12)
```
## Finding the qmi8658 on the I2C bus.
In order to find connected I2C modules we can scan all addresses (0 .. 127) and report back those addresses, where a module responds. Such a program is `i2cScan.py`.

Here is a screen shot showing the results of i2sScan when running on the esp32s3 mini pro with no sensors connected but the one available on the CPU card:

<img width="559" height="350" alt="image" src="https://github.com/user-attachments/assets/b82c3b6f-764a-4c81-83c9-ee2ec7d07f80" />

We will learn more about the qmi8658 in a dedicated Wiki page.