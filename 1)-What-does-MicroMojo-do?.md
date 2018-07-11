The **MicroMojo** allows you to generate different types of signal to control elements on a microscope or an experimental set-up:

* [Laser triggering](#laser-triggering)
* [TTL](#ttl)
* [Servo](#servo)
* [PWM](#pwm)
* [Analog read-out](#analog-read-out)

## Laser triggering

Cameras (whether EMCCD or sCMOS) are usually delivered with an output cable to trigger devices. The trigger output is a TTL signal (high/low) that notify the devices when the camera is registering the pixel values or when it is exposing. Connecting directly the lasers trigger input (when it is available) to the camera trigger output has the advantage to prevent unnecessary exposure of the sample to laser light: the laser is only emitting when the camera is exposing. 

However, direct triggering is not flexible and does not allow for pulsing the lasers to reduce effective laser power or alternating the triggering between two lasers. **MicroMojo** act as a modulator of the camera signal to produce a laser trigger that can be pulsed or synchronized between lasers. **A camera signal must be provided to the Mojo (refer to [[Pins-mapping]] for the input\output pins).**

:exclamation: **Do not supply the camera signal with more than 3.3V to the Mojo**

**MicroMojo** offers several trigger mode:

| Trigger mode | Parameters | Description  |
| :-------------: |:-------------:| :-----:|
| OFF|  | The laser is always off|
| ON      |  | The laser is always on |
| RISING| **duration** | The laser is pulsed for _duraction_ micro-seconds, on each **rising** edge |
| FALLING| **duration** | The laser is pulsed for _duraction_ micro-seconds, on each **falling** edge |
| CAMERA|  | The laser is follows the camera trigger |

Currently, the mojo has been written for six lasers (see [[Pins-mapping]]). You need to only provide a single camera input. In addition to **mode** and **duration**, a third parameter can be set: the **sequence**. The **sequence** corresponds to a 16 bits number which encode a sequence of trigger. The Mojo reads the binary number from the most-significant bit to the least significant one. If the bit is 1, then the laser will be triggered during the next camera exposure. If it is 0, it will not be triggered. The sequence is applied in RISING, FALLING and CAMERA modes. The Micromanager adapter takes a number between 0 and 65535 corresponding to the decimal version of the binary sequence. Finally, the lasers are synchronized, allowing alternating sequences for instance (see examples).  

**Examples**:


| Decimal      |       Binary |    Description  |
| :-------------: |:-------------:| :-----:|
| 0| 0000000000000000 | The laser is always off| 
| 65535 | 1111111111111111 | The laser is always on| 
| 43690 | 1010101010101010 | The laser is on every two triggers (starting with on)| 
| 51884 | 1100101010101100 | See pattern | 
| **Laser1**: 43690 <br> **Laser2**: 21845| 1010101010101010 <br> 0101010101010101  | **Laser1** and **Laser2** are alternating| 

Use a [binary-to-decimal converter](https://www.binaryhexconverter.com/binary-to-decimal-converter "One binary to decimal converter") to get the sequence right.

**Summary for Micro-manager**, for each laser (number = #):

| Property  |  Description |  Use|
| :-------------: |:-------------:| :-----:|
| Mode# | Triggering mode of the laser <br>(OFF\ON\RISING\FALLING\CAMERA)| OFF = 0 <br> ON = 1 <br> RISING = 2 <br> FALLING = 3 <br> CAMERA = 4| 
| Duration# | Pulse length of the trigger in us <br>(RISING\FALLING modes)| 0-65535 us| 
| Sequence# | Decimal value corresponding to a 16 bits <br>binary sequence of ON and OFF <br>(RISING\FALLING\CAMERA modes) | 0-65535| 

For debugging, consult the [[FAQ]].

## TTL

TTL signals are often used to set a device on or off. A typical use are electronic flip-mirrors, in which a TTL low will send the mirror to its _out_ position, and a TTL high to its _in_ position. **MicroMojo** has currently six TTL signals  (see [[Pins-mapping]]).

| Property |  Value |
| :-------------: |:-------------:| 
| ON | 1 |
| OFF | 0 |

## Servo

Servos typically require three signals: power, ground and position. The Mojo has two different power outputs **+V** (3.3V) and **RAW** (5V). These can be used to drive the servos power, in addition to one of the **GND** pin. The position signal is delivered by the pin corresponding to the servo (see [[Pins-mapping]]).

A [servo position signal](https://en.wikipedia.org/wiki/Servo_control "Wikipedia Servo control") is usually a PWM signal between 1ms and 2 ms. The **MicroMojo** follows this standard with a resolution on the pulse width of 16 bits:

| Position |  Value |
| :-------------: |:-------------:| 
| Minimum | 0 |
| Maximum | 65535 |

## PWM
## Analog read-out

:exclamation: **Do not supply inputs with more than 3.3V to the Mojo**

The Mojo has eight analog read-out pins. Using the **MicroMojo**, you can read-out the measured voltage scaled to 0-1024:

| Mojo read-out |  Voltage|
| :-------------: |:-------------:| 
| 0 | 0V |
| 1024 | 3.3V|