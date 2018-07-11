# Debugging

### The laser trigger provides no signal

1. Make sure that you are measuring the right pin.
2. Test if you get a signal when setting the **mode** to **ON**. (In Micromanager, **mode = 1**)
3. If the ON/OFF modes are working but not the other modes, verify that the **camera** signal is a square trigger pattern.
4. If the camera signal is fine, then also check that **duration** is not 0 (and large enough to be detected) for RISING/FALLING modes and that **sequence** is equal to **65535** (or 1111111111111111 in binary).

### I use several servos with the Mojo, and their behaviour is not reproducible

The Mojo cannot drive too many servos at the same time. Servos need three inputs: power, ground and signal. In particular, large servos will not work properly if the supplied power is smaller than 5V, which is the case of the Mojo (3.3V). Therefore:
* If you need to drive (= supply the power) several servos with the Mojo, consider using an additional power supply to the Mojo.
* If you need to drive a large servo, use the **RAW** pin on the Mojo, which supplies 5V.
* Consider driving the servo with an external source, while using the Mojo servo output as the servo signals. (do not forget to link the ground).

### I cannot upload the firmware to the Mojo

Example (the error might be different):

![image005](https://user-images.githubusercontent.com/6367888/42569539-179c1444-8511-11e8-8071-ccd582d1567e.jpg)

Such error can arise due to the discontinuation of ISE support (Xilinx) for Windows version later than 7. Please refer to [Installing ISE](https://embeddedmicro.com/pages/installing-ise) for some workarounds.

In the case of Windows 8 and 10 (64 bits), you might need to refer to [this page](https://www.eevblog.com/forum/microcontrollers/guide-getting-xilinx-ise-to-work-with-windows-8-64-bit/), and in particular:
* Fixing Project Navigator, iMPACT and License Manager
* Fixing PlanAhead not opening from 64-bit Project Navigator

[Solution by BytesGuy on www.eevblog.com/forum](https://www.eevblog.com/forum/microcontrollers/guide-getting-xilinx-ise-to-work-with-windows-8-64-bit/)
![win8-10](https://user-images.githubusercontent.com/6367888/42575195-350780c2-8520-11e8-9834-98c1ac038ca2.PNG)

Note that it requires to replace a bat file with the one attached to the message on the forum. The difference between the original file and the one attached to the post if the following: all occurrences of "win64" are replaced by "win32", forcing the PlanAhead to execute its 32 bits version (regardless of the required architecture).

# Electronics

### I use the PWM output with a low-pass filter to produce an analog signal, but the device seems to not work to its full capacity. 

If the device expects a 0-5V analog signal, then the 3.3V of the Mojo might not be enough, make sure that after the low-pass filter, the signal goes from 0-5V.

### My device has a TTL input trigger but it does not reach its full capacity when triggering with the Mojo (Laser, PWM...)

See previous point.

# Changing the source code

### How to change a signal corresponding pin?

Except for the analog read-out pins, every signal's pin can be channeled to a different pin. Open the _MicroMojo/Firmware/constraint/user.ucf_ file and modify the pin number. You will then need to recompile the Lucid code and upload it to the mojo.

### How can I change the number of devices?

(to be described)

### How can I change the trigger sequence to more than 16 bits?

(to be described)