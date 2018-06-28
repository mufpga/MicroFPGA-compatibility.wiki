The MicroMojo allows you to generate different types of signal to control elements on a microscope or an experimental set-up:

* Laser triggering
* TTL
* Servo
* PWM
* Analog read-out

## Laser triggering

Cameras (whether EMCCD or sCMOS) are usually delivered with an output cable to trigger devices. The trigger output is a TTL signal (high/low) that notify the devices when the camera is registering the pixel values or when it is exposing. Connecting directly the lasers trigger input (when it is available) to the camera trigger output has the advantage to prevent unnecessary exposure of the sample to laser light: the laser is only emitting when the camera is exposing. 

However, direct triggering does not allow for 