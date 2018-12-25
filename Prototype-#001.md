find the shopping list for this prototype [here](https://github.com/weinzmi/ergoFACE/wiki/Shopping-list/)

# Hardware
## Connector
<img src=https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/DAUM_signal_cable_connector.jpg width="300">

has to fit to the female/male connector cable from the DAUM drive drain and has to fit to the specification of the **Analog Signals / Cable**

the connector seems like a MOLEX connector type

[3901-3043 - Crimpgehäuse 4P - Molex](https://www.distrelec.at/de/crimpgehaeuse-4p-molex-3901-3043/p/14402006)


# Software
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


## first state machine
### Diagram
![Basic State Diagram - prototype 001](https://github.com/weinzmi/ergoFACE/blob/prototype-concept/images/wiki/Basic%20State%20Diagram%20-%20prototype%20001.png)

### Code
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


### Diagram generated by transitions
#### Auto transitions = True
![first generated statdiagram](https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_transition_diagram.png)
#### Auto transitions = False
![auto transitions = False](https://github.com/weinzmi/ergoFACE/blob/master/images/wiki/ergoFACE_transition_diagram_wo_autotransitions.png)