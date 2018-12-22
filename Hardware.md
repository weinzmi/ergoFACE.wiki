# DAUM - Ergobike 8008
the information and documentation needed to start this project can be looked up on the internet. Thanks to a great documentation from the company DAUM, there are lots of helpful support files, hints, tips & tricks.

* [Technical fundamentals](http://www.daum-electronic.de/de/download/ser-bike/antrieb-technischer-aufbau.pdf)

## Approach
even dough the DAUM has a serial (RS232) connector integrated in the cockpit, the aim of this project is to disconnect the cockpit and instead run the logic and do the signal processing inside the ergoFACE.
This requires the ergoFACE to have the minimum functional requirements to be implemented.

## MFR - Hardware point of view
- low cadence brake off
- 0 cadence brake off
- ...

## Technical fundamentals
the construction of the DAUM makes it possible to have a plug&play kind of **approach** when connecting the ergoFACE, due to the connector plug in the signal cable.
### Cockpit
is for control and visualization of the acutal and setpoint values - not going deeper into detail
it is connected to the **drive train** via a 4-wire cable
### Drive train
the drive train sends and receives **signals ** to and from the cockpit.
### Signals
- GREEN - +5V; supply voltage
- BROWN - GND; Ground
- WHITE - RPM; rectangular pulse, cadence
- YELLOW - Brake; pulse width modulated brake signal for the elektro magnetic brake



