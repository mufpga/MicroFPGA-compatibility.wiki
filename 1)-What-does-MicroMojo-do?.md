The **MicroMojo** allows you to generate different types of signal to control elements on a microscope or an experimental set-up:

* Laser triggering
* TTL
* Servo
* PWM
* Analog read-out

## Laser triggering

Cameras (whether EMCCD or sCMOS) are usually delivered with an output cable to trigger devices. The trigger output is a TTL signal (high/low) that notify the devices when the camera is registering the pixel values or when it is exposing. Connecting directly the lasers trigger input (when it is available) to the camera trigger output has the advantage to prevent unnecessary exposure of the sample to laser light: the laser is only emitting when the camera is exposing. 

However, direct triggering is not flexible and does not allow for pulsing the lasers to reduce effective laser power or alternating the triggering between two lasers. **MicroMojo** act as a modulator of the camera signal to produce a laser trigger that can be pulsed or synchronized between lasers. **A camera signal must be provided to the Mojo (refer to [[Pins-mapping]] for the input\output pins).**

**MicroMojo** offers several trigger mode:

| Trigger mode | Parameters | Description  |
| :------------- |:-------------:| :-----:|
| OFF|  | The laser is always off|
| ON      |  | The laser is always on |
| RISING| **duration** | The laser is pulsed for _duraction_ us, on each **rising** edge |
| FALLING| **duration** | The laser is pulsed for _duraction_ us, on each **falling** edge |
| CAMERA|  | The laser is follows the camera trigger |

Currently, the mojo has been written for six lasers (see [[Pins-mapping]]). You need to only provide a single camera input. In addition to **mode** and **duration**, a third parameter 