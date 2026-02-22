# The QMI8658 IMU
The QMO8658 contains an x,y,z accelerometer and a x,y,z gyroscope and is therefore an **I**nertial **M**easurement **U**nit with 6 **D**egrees **O**f **F**reedom: a 6 DOF IMU for short.
The QMI8658 is mounted on the back side of the board. A simple driver for the IMU is distributed in the esp32s3 mini pro firmware. Unfortunately this driver supports only a very limited set of functions, which the chip provides.
In the repository I include the driver source, which was directly copied from the [wemos repository](https://github.com/wemos/micropython-lib/blob/master/micropython/drivers/imu/qmi8658/qmi8658.py). All I did was to pass the Chinese comments through Google Translate.
## Measuring linear acceleration
The accelerometer in the QMI8658 measures linear acceleration, or, to be more precise, the force associated with acceleration in units of g. When laying the esp32s3 mini pro flat on a table and measuring the acceleration without moving the board, this is what we will see:

<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/379873f2-dd79-42e6-91fc-4c6b6904f6b5" />

The blue and orange lines are the measured x and y acceleration values, which are essentially zero (as expected), while the green line, showing the z component of the acceleration vector shows a value of -1g. This corresponds to the gravitational acceleration.
When moving the device in x direction (left right):

<img width="773" height="332" alt="acc_x" src="https://github.com/user-attachments/assets/2d8ecf70-8265-4c94-a2e7-7d374d508282" />

## A new driver
The qmi8658 driver provided in the MicroPython firmware only uses a very limited number of features that the IMU provides. In order to better understand the chip, I decided to write my own driver: _qmi8658-uli_.
There are a number of example programs demonstrating the use of this driver. 
* `qmi8658_test.py`: reads the accelerometer or the gyroscope data and prints them. You can plot the results with the thonny plotter. This program also demonstrates how to use the calibration procedure provided by the chip.
* `qmi8658_test_fifo.py`: works like `qmi8658_test.py`, but the FIFO is enabled and the data are read from the FIFO. 
* `qmi_temp.py`: reads and prints the chip's internal temperature
* `qmi8658_selftest.py`: runs the self tests. The accelerometer self test works as described in the data sheet, but the gyroscope test does not. I follow the procedure described in the data sheet but the self test fails even though the gyroscope works fine.
* `qmi8658_odr_test.py. Changes the output data rate and observes the number of samples read within 10 s
* `qmi8658_angle.py`: measure the inclination of the board with respect to the x-axis (rotation around the x-axis). It does this using the accelerometer, making use of the change in the gravitational component, when the board is titled, and it uses the gyroscope, integrating its values. The gyroscope measures the rotational speed and integration results in an angle.

the y direction (foreward, backward)

<img width="773" height="332" alt="acc_y" src="https://github.com/user-attachments/assets/9f7cc682-4bbd-42ae-bbab-a283a87b2e25" />

and the z direction (up, down)

<img width="773" height="332" alt="acc_z" src="https://github.com/user-attachments/assets/1176519b-9ca3-4874-90d4-34c79c1ead5e" />

we see the expected behavior. In the z-direction, the acceleration due to the movement is added to the gravitational acceleration.

## The gyroscope
The gyroscope measures the rotational speed around the 3 axis. Again we start off having the board laying on the table:

<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/d2d0f7fb-51c4-47db-97c3-6397aebd1a64" />

All three gyroscope values are close to zero. The differences we see are due to auto-scaling of the plotting.
This can easily be seen, when rotating the device around the x axis:

<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/2e4130bb-62b4-4b40-ac31-c4bdd0d11951" />

The unit here is **d**egrees **p**er **s**econd (dps).

<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/c0476719-519f-4596-b55c-c66317024df6" />

Same for the rotation around the y axis:

<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/dc2e5f82-76f7-434a-90f3-f32f4711fc02" />

and the z axis.


<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/c645e69f-22fd-47f7-820b-a5a0090b3117" />

It is not easy to produce rotations purely around a single axis, when you do this by hand. For this reason you also see an effect on the other axis.

## Data sheets
There are several versions of QMI8658 data sheets around:
* [rev 0.9](https://qstcorp.com/upload/pdf/202202/QMI8658C%20datasheet%20rev%200.9.pdf)
* [rev A](https://www.qstcorp.com/upload/pdf/202301/13-52-25%20QMI8658A%20Datasheet%20Rev%20A.pdf)
* [rev D](https://www.qstcorp.com/upload/pdf/202512/13-52-25%20QMI8658A%20Datasheet%20Rev%20D.pdf)

The first two of them mention the Sensor Fusion vector DSP co-processor. While the rev 0.9 data sheet describes how to set up reading quaterion and velocity increment registers, rev A only mentions the co-processor, but gives no information on how to set it up. Rev D does not mention it at all. I tried to follow the description in the rev. 0.9 document, but unfortunately, I failed. It turns out that in my revision 0x7b chip, the registers are available but the co-processor is absent or does not work. At least this is what ChatGPT tells me.

## A new driver
The qmi8658 driver supplied in the MicroPython firmware image only uses a very limited number of the facilities provided by the QMI8658 chip. For this reasons and for the sake of better understanding the QMI8658, I decided to write my own driver (qmi8658-uli). It consists of 3 parts:
* `QMI8658_const.py: providing the addresses of all QMI8658 registers.
* `QMI8658_i2c.py`: treating the I2C bus
* *QMI8658.py`: containing most of the access functions. All these files must be uploaded to the esp32s3 but only the QMI8658 class, provided by `QMI8658.py` must be imported.
There are also a number of example programs, showing, how to use the driver.
* `qmi8658_test.py`: reads the accelerometer or the gyroscope (a small change in the code, which is indicated in comments)
* `qmi8658_test_fifo.py`: does the same thing as `qmi8658_test.py` but enables the FIFO and reads the measurement results from the FIFO.
* `qmi8658_temp.py`: Reads the chip's internal temperature
* `qmi8658_odr_test.py`: Changes the output data rate (ODR) and prints the number of samples read within 10 s.
* `qmi8658_selftest.py`: Runs the selftests. The accelerometer selftest works fine, but the gyroscope selftest fails. I follow the instructions in the data sheet point for point but the command in never executed.
* `qmi8658_angle.py`: The inclination of the board can be measured through accelerometer measurements, making use of the change in the gravitational components seen of the different accelerometer axis (subject to  noise induced my vibration). It can also be measured with the gyroscope, which measures the rotational speed around the x,y,z axis, through integration (subject to long term drift). This example uses both methods and compares the results.  