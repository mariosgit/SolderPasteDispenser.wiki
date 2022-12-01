Marlin G-Code docs are there https://marlinfw.org/meta/gcode/

### Used

* G0 - move
* G28  - home, run into endstops and set zero.
* G90 - absolute mode
* G91 - relative mode (for playing around ?)
* M114 - report position
* M302 S0 - cold extrude - enables the extruder motor without having to heat up things.

### To be used ?

* G1 - move with running extrusion
* G92 - Set position - could be used for zeroing

### How to ???

* Change speed ? Is it feedrate ? Set max feedrate for XY to 100mm/s: ```M203 X100 Y100``` or ```G0 F1500       ; Set the feedrate to 1500 mm/min```.
