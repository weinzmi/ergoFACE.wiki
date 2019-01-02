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

### Code - basic
this code is the result of theorethical thoughts and lessons learned by transitions readme and examples:
https://github.com/pytransitions/transitions#quickstart

```python
# Import
import time

# LOGGING
# Set up logging; The basic log level will be DEBUG
import logging
logging.basicConfig(level=logging.DEBUG)
# Set transitions' log level to INFO; DEBUG messages will be omitted
logging.getLogger('transitions').setLevel(logging.INFO)

# Diagram initialization
import os, sys, inspect, io

cmd_folder = os.path.realpath(
    os.path.dirname(
        os.path.abspath(os.path.split(inspect.getfile( inspect.currentframe() ))[0])))

if cmd_folder not in sys.path:
    sys.path.insert(0, cmd_folder)
    
from transitions import *
from transitions.extensions import GraphMachine
from IPython.display import Image, display, display_png

# Basic initialization
class ergoFACE(object):

    def is_valid(self):
        return True
    
    def is_not_valid(self):
        return False
    
    def is_also_valid(self):
        return True

    def __init__(self):
        self.wattage = 0
        self.cadence = 0
    
    # graph object is created by the machine
    def show_graph(self, **kwargs):
        stream = io.BytesIO()
        self.get_graph(**kwargs).draw(stream, prog='dot', format='png')
        display(Image(stream.getvalue()))

    
    # Note that the sole argument is now the EventData instance.
    # This object stores positional arguments passed to the trigger method in the
    # .args property, and stores keywords arguments in the .kwargs dictionary.
    def set_environment(self, event):
        self.wattage = event.kwargs.get('wattage', 0)
        self.cadence = event.kwargs.get('cadence', 0)

    def print_pressure(self): print("Current cadence is %.2f rpm." % self.cadence)

wattage = ergoFACE()

from transitions import Machine


# The states of wattage
# norpm - there is no rotation of the pedals
# rpm - there is at least a noticable RPM signal detected
# toolowcadence - the cadence is to low for the assigned power output (wattage)
# toohighcadence - the cadence is to high for the assigned power output (wattage)
states=['norpm', 'rpm', 'toolowcadence', 'toohighcadence']

# Transitions between states. 
transitions = [
    { 'trigger': 'pedaling', 'source': 'norpm', 'dest': 'rpm' },
    { 'trigger': 'pedalinglow', 'source': 'rpm', 'dest': 'toolowcadence' },
    { 'trigger': 'pedalinghigh', 'source': 'rpm', 'dest': 'toohighcadence' },
    { 'trigger': 'pedaling', 'source': 'toolowcadence', 'dest': 'rpm' },
    { 'trigger': 'pedaling', 'source': 'toohighcadence', 'dest': 'rpm' },
    { 'trigger': 'stoppedaling', 'source': 'rpm', 'dest': 'norpm' },
    { 'trigger': 'stoppedaling', 'source': 'toolowcadence', 'dest': 'norpm' },
    { 'trigger': 'stoppedaling', 'source': 'toohighcadence', 'dest': 'norpm' }
]




# Initialize
machine = Machine(wattage, states=states, transitions=transitions, send_event=True, initial='norpm')
machine.add_transition('norpm', 'rpm', 'toolowcadence', 'toohighcadence', before='set_environment')


# Now wattage maintains state...
wattage.state
# >>> 'norpm'

time.sleep(2)

# And that state can change...
# forcing the state without a trigger
wattage.pedaling()
# get the status
wattage.state
# >>> 'rpm'

time.sleep(2)

# set the event data for pedaling
# wattage.pedaling(wattage=150, cadence=90)  # keyword args
# wattage.print_cadence()
# >>> 'Current cadence is 90 rpm.'

time.sleep(2)

# set at triger to change the state
wattage.trigger('stoppedaling')
# get the status
wattage.state
# >>> 'norpm'

time.sleep(2)

# Generating diagram of model ergoFACE
model = ergoFACE()
machine = GraphMachine(model=model, 
                       states=states, 
                       transitions=transitions,
                       initial='norpm',
                       show_auto_transitions=True, # default value is False
                       title="ergoFACE transition diagram",
                       show_conditions=True)
model.show_graph()
machine.get_graph().draw('ergoFACE_transition_diagram.png', prog='dot')
```

https://github.com/weinzmi/ergoFACE/blob/prototype-concept/src/transitions/test/prototype001.py

### shell output

```console
pi@raspberry:~/ergoFACE $ git pull
remote: Enumerating objects: 11, done.
remote: Counting objects: 100% (11/11), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 6 (delta 3), reused 0 (delta 0), pack-reused 0
Entpacke Objekte: 100% (6/6), Fertig.
Von https://github.com/weinzmi/ergoFACE
   cbb0e5a..8e77956  prototype-concept -> origin/prototype-concept
Aktualisiere cbb0e5a..8e77956
Fast-forward
 src/transitions/test/simpletestmachine.py | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
pi@raspberry:~/ergoFACE $ python src/transitions/test/simpletestmachine.py 
INFO:transitions.core:Exited state norpm
INFO:transitions.core:Entered state rpm
INFO:transitions.core:Exited state rpm
INFO:transitions.core:Entered state norpm
<IPython.core.display.Image object>
INFO:transitions.extensions.diagrams:Returning graph of the first model. In future releases, this method will return a combined graph of all models.
pi@raspberry:~/ergoFACE $ 
```


### Diagram generated by transitions - basic
#### Auto transitions = True
![first generated statdiagram](https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_transition_diagram.png)
#### Auto transitions = False
![auto transitions = False](https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_transition_diagram_wo_autotransitions.png)

### Code - detail
coming soon

### Diagram generated by transitions - detail
coming soon

## Threads
- Safety

for the purpose of failsafe and machine safety

- PWM

Sending signal to DAUM

- Program (Training)

Sleep/wait for the duration of sequences inside the training

## Watt Program

## Code
```python
import os
import sys
import yaml
import time

# ########################
# Watt program list and selection
# ########################

# TBD change to automatic directory detection
items = os.listdir("/home/pi/ergoFACE/src/wattprograms")

fileList = []

for names in items:
    if names.endswith(".yaml"):
        fileList.append(names)

cnt = 0
for fileName in fileList:
    sys.stdout.write( "[%d] %s\n\r" %(cnt, fileName) )
    cnt = cnt + 1


fileName = int(raw_input("\n\rSelect log file [0 - " + str(cnt - 1) + "]: "))
print(fileList[fileName])

# ########################
# Watt Program execution
# ########################


f = open(fileList[fileName])
program = yaml.safe_load(f)
f.close()

for program_id in program():
    duration = program[program_id]['Duration'] 
    watt = program[program_id]['Watt'] 
    print watt," Watt will be applied for ",duration,"seconds"
    time.sleep(duration)
```


### YAML
For each watt program (training), define a YAML structure, e.g.: Program 11

```Yaml
     Seq1:
          Duration: 180
          Watt: 110
     Seq2:
          Duration: 60
          Watt: 200
         ...
```

watt programs can be found here:
https://github.com/weinzmi/ergoFACE/tree/prototype-concept/src/wattprograms

## Watt set points

Define per sequence, duration in seconds and watt.
The wattage values are absolute values, and during training, there can be applied an offset(+/-) wattage at any time to decrease or increase efforts.
