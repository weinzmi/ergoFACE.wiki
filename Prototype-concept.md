## Milestones
- [ ] Reverse engineering of signals
- [ ] Analog simulation of SET POINT values
- [ ] safety/fail-safe compliance
- [x] WATT program simulation
- [ ] Read / write values per webserver
- [ ] Logging of training data

# concept
## first sketch of idea
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/EF_first_sketsh.jpg width="300">

find the shopping list for this prototype [here](https://github.com/weinzmi/ergoFACE/wiki/Shopping-list/)

## Shopping list

this is the shopping list for the first prototype [001](https://github.com/weinzmi/ergoFACE/wiki/Prototype-%23001) of the ergoFACE



| Items         | shop          | price | comment |
| ------------- |:-------------:| -----:|-------------|
| DAUM Ergobike 8008 TRS | willhaben | €75 | electronics damaged !? |
| Osziloscope | [amazon](https://www.amazon.de/dp/B07G8B8WPV/?coliid=I3J3IQ2U087THK&colid=2ROOO5YBU43QZ&psc=0&ref_=lv_ov_lig_dp_it) | €44 | for signal reverse engineering |
| Soldering kit | [amazon](https://www.amazon.de/dp/B07FBDQV96/?coliid=I7TRVN7LLEVJS&colid=2ROOO5YBU43QZ&psc=0&ref_=lv_ov_lig_dp_it) | €23 | because everybody needs new tools |
| Maker starter kit | [amazon](https://www.amazon.de/dp/B06VTH7L28/?coliid=I34V350GACPAJ2&colid=2ROOO5YBU43QZ&psc=0&ref_=lv_ov_lig_dp_it) | €40 | might come handy for other projects |
| Raspberry Pi 3 B+ | [amazon](https://www.amazon.de/dp/B07BFH96M3/?coliid=I10GO6EJH8ILCQ&colid=2ROOO5YBU43QZ&psc=0&ref_=lv_ov_lig_dp_it) | €40 | why not! |
| **TOTAL**|  | **€222**| ok for a hobby ;) |





# Hardware
## first board and schematics
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_prototype_concept_Steckplatine.png width="300">

since the drive train board is supplied by a +5V signal, there is no need to "drive" this circuit from ergoFACE. To avoid signal problems, the GND (Ground) is connected from drive train board to the ergoFACE. The PWM signal for the electro magnetic brake will be simulated with the GPIO pin 24

**#TBD if the RPi 3,3V PWM signal fits to DAUM? This has to be evaluated with the oscilloscope**

## GPIOs
### PWM - Pulse with modulation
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

MOLEX connector type

[3901-3043 - Crimpgehäuse 4P - Molex](https://www.distrelec.at/de/crimpgehaeuse-4p-molex-3901-3043/p/14402006)

the connector will just be unplugged and bridged with cable extensions.


# Software

## Virtual Raspberry Pi

setting up Raspberry Pi desktop image on virtual box for testing github connection and first code
- https://webnist.de/wie-man-raspberry-pi-desktop-unter-virtualbox-einrichtet/
- https://www.raspberrypi.org/downloads/raspberry-pi-desktop

## Installation
### Transitions
https://github.com/pytransitions/transitions#installation
```
pip install transitions
```

... or clone the repo from GitHub and then:

```
python setup.py install
```
### Diagrams
https://github.com/pytransitions/transitions#-diagrams

```
pip install pygraphviz  # install pygraphviz manually...
pip install transitions[diagrams]  # ... or install transitions with 'diagrams' extras
```
if this fails, try:
```
sudo apt-get install python-dev graphviz libgraphviz-dev pkg-config
```
then
```
sudo pip install pygraphviz
```

and you
```
pip install --upgrade IPython
```

### GIT
git clone -b prototype-concept https://github.com/weinzmi/ergoFACE.git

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
### Design - basic
![Basic State Diagram - prototype 001](https://github.com/weinzmi/ergoFACE/blob/prototype-concept/images/wiki/Basic%20State%20Diagram%20-%20prototype%20001.png)
### Design - detail
![Detailed State Diagram - prototype 002](https://github.com/weinzmi/ergoFACE/blob/prototype-concept/images/wiki/Detailed%20State%20Diagram%20-%20prototype%20002.png)

### Diagram generated by transitions - basic

![Statemachine](https://github.com/weinzmi/ergoFACE/blob/master/src/ergoFACE_transition_diagram.png)

## Threads
- Safety

for the purpose of failsafe and machine safety

- PWM

Sending signal to DAUM

- Program (Training)

Sleep/wait for the duration of sequences inside the training


