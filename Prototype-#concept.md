# concept
## first sketch of idea
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/EF_first_sketsh.jpg width="300">




# Hardware
## first board and schematics
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_prototype_concept_Steckplatine.png width="300">

since the drive train board is supplied by a +5V signal, there is no need to "drive" this circuit from ergoFACE. To avoid signal problems, the GND (Ground) is connected from drive train board to the ergoFACE. The PWM signal for the electro magnetic brake will be simulated with the GPIO pin 24

**#TBD if the RPi 3,3V PWM signal fits to DAUM? This has to be evaluated with the oscilloscope**

## GPIOs
### PWM - Pulse with modulation
<img src=https://i.stack.imgur.com/nwFja.png width="300">

details on PWM:
[RPI Drive servo by PWM (wiringpi / C programming)](https://www.raspberrypi.org/forums/viewtopic.php?t=182804)

the GPIOs will be used to receive and send the analog signals via the connection cable
### WiFi
#### standard
standard mode will be used, if there is an other wifi available,The ergoFACE and the mobile device have to be logged into the existing network. This will apply to the ethernet connection as well.
#### AdHoc WiFi / WiFi Hotspot
Hot spot mode will be used, if there is no other wifi available. The ergoFACE will create a hot spot and the smart device has to be logged into the ergoFACE wifi.

[Setting up a Raspberry Pi as an access point in a standalone network (NAT)](https://github.com/raspberrypi/documentation/blob/master/configuration/wireless/access-point.md)

## Connector
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/DAUM_signal_cable_connector.jpg width="300">

has to fit to the female/male connector cable from the DAUM drive drain and has to fit to the specification of the **Analog Signals / Cable**

the connector seems like a MOLEX connector type

[3901-3043 - Crimpgehäuse 4P - Molex](https://www.distrelec.at/de/crimpgehaeuse-4p-molex-3901-3043/p/14402006)

# Software
## Virtual Raspberry Pi
setting up Raspberry Pi desktop image on virtual box for testing github connection and first code
- https://www.raspberrypi.org/downloads/raspberry-pi-desktop

## GPIO
[a simple test PWM test script](https://github.com/weinzmi/ergoFACE/blob/prototype-concept/build/pwm/simplePWM.py)

Function | Parameter | Description |
---- | ---- | ---- |
p = GPIO.PWM(pin, freq) | pin – pin number/GPIO number, freq – frequency of the PWM | Creates an PWM instance and assigns it to variable p |
p.start(dutyCycle) | dutyCycle – Starting duty cycle | Values from 0.0 to 100.0 | Starts the PWM |
p.ChangeFrequency(freq) | freq – new Frequency in Hertz	 | Changes the frequency of the PWM |
p.ChangeDutyCycle(dutyCycle) | dutyCycle – new duty cycle Values from 0.0 to 100.0 | Changes the duty cycle of the PWM |
p.stop() | none | Stops the PWM | 

## State machine
to structure the procedures an restrict to specific use cases, I would like to use a state machine.

here are some projects that are considured:
- [Transitions](https://github.com/pytransitions/transitions)
