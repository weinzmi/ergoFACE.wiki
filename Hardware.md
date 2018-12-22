# DAUM - Ergobike 8008 TRS

<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/DAUM_complete.jpg width="300">

the information and documentation needed to start this project can be looked up on the internet. Thanks to a great documentation from the company DAUM, there are lots of helpful support files, hints, tips & tricks.

* [Technical fundamentals](http://www.daum-electronic.de/de/download/ser-bike/antrieb-technischer-aufbau.pdf)

## Approach
even dough the DAUM has a serial (RS232) connector integrated in the cockpit, the aim of this project is to disconnect the cockpit and instead run the logic and do the signal processing inside the ergoFACE.
This requires the ergoFACE to have the minimum functional requirements to be implemented.

## MFR - minimum functional requirements; Hardware point of view
- low cadence brake off
- 0 cadence brake off
- ...

## Technical fundamentals
the construction of the DAUM makes it possible to have a plug&play kind of **approach** when connecting the ergoFACE, due to the connector plug in the signal cable.
### Cockpit

<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/DAUM_cockpit.jpg width="300">

is for control and visualization of the actual and set point values - not going deeper into detail
it is connected to the **drive train** via a 4-wire cable
### Drive train
the drive train sends and receives **analog signals** to and from the cockpit.
### Analog Signals / Cable
- GREEN - +5V; supply voltage
- BROWN - GND; Ground
- WHITE - RPM; rectangular pulse, cadence
- YELLOW - Brake; pulse width modulated brake signal for the electro magnetic brake

# ergoFACE
## Raspberry Pi 3b
### GPIOs
the GPIOs will be used to receive and send the analog signals via the connection cable
### WiFi
#### standard
standard mode will be used, if there is an other wifi available,The ergoFACE and the mobile device have to be logged into the existing network. This will apply to the ethernet connection as well.
#### AdHoc WiFi / WiFi Hotspot
Hot spot mode will be used, if there is no other wifi available. The ergoFACE will create a hot spot and the smart device has to be logged into the ergoFACE wifi.

[Setting up a Raspberry Pi as an access point in a standalone network (NAT)](https://github.com/raspberrypi/documentation/blob/master/configuration/wireless/access-point.md)

## Connector
has to fit to the female/male connector cable from the DAUM drive drain and has to fit to the specification of the **Analog Signals / Cable**

