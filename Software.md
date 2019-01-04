# branches
* [prototype-concept (very basic functionality)](https://github.com/weinzmi/ergoFACE/tree/prototype-concept)
* [prot - first prototype in commandline](https://github.com/weinzmi/ergoFACE/tree/prot)
* [fullstack - doing the fullstack with django, SQLite, node.js,....](https://github.com/weinzmi/ergoFACE/tree/fullstack)


# Requirements
- [ ] Webserver
  - [ ] I/O GUI
- [x] Datalogging
  - [x] CSV
    - time [dd.mm.yyyy-hh:mm:ss]
    - power [Watt]
    - cadence [RPM]
  - [ ] SQLite
- [x] Simulation
  - [x] Traingin programs [yaml files]
  - [x] GPIO output [0-100% = 0/25 - 800W]
- [x] Finite state machine

## MFR - minimum functional requirements; failsafe
- [ ] low cadence reduction of wattage and bouncing back as soon as cadence is ok
- [x] 0 cadence brake off
- [ ] ERROR handling

# Prototyping

https://github.com/weinzmi/ergoFACE/wiki/Prototype-concept

## Fullstack approach:
- python
- django
- sqlite
- node.js
- HTML
- css



