# Overview

[Coderbot](http://www.coderbot.org/) is a framework for building programs that can access Raspberry Pi peripherals using [Blockly](https://code.google.com/p/blockly/). Blockly is a web-based visual programming language and Coderbot provides a ([Flask](http://flask.pocoo.org/)-based) web server for creating Blockly programs remotely in your web browser and executing them on the Pi. 

#### Step by step example
1. Coderbot has started on a private LAN and is accessed on 10.0.0.10:8080
1. A user can load 10.0.0.10:8080 in their web browser provided they are connected to the same private LAN
1. On the Coderbot website the user make a program in Blockly and presses Run
  1. Blockly code is translated to Python, send to the Pi, and finally executed.
  1. The user can preview the translated Python code by clicking Show

#### In more detail…
1. The move forward Blockly puzzle piece is translated to `get_motion().move(dist=1.5)` in python. 
1. The Flask-based webserver calls `handle_program_exec()` in [`main.py`](https://github.com/explosivose/coderbot_lboro/blob/master/main.py#L176) which gets the code from the client and instantiates a new python program using that code (using the classes defined in [`program.py`](https://github.com/explosivose/coderbot_lboro/blob/master/program.py))
1. In our example, `getmotion().move(dist=1.5)` in `program.py` eventually results in PWM output on the GPIO pins. 