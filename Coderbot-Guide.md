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

# Coderbot Usage
This section explains how to start Coderbot and what the required software packages do.

## Installing Coderbot
Installing from scratch is covered [here](http://www.coderbot.org/en/how_to_build_sw.html). Some of the scripts required are located in `~/coderbot/scripts/` and don't need to be re-created. There are tutorials online for downloading and compiling OpenCV which is required for the Raspberry Pi Camera. This process takes a *very* long time, so periodically we'll create and upload images of SD cards to avoid having to install from scratch. 

### SD Card Images
[26/06/2015 (16GB)](https://drive.google.com/file/d/0B8iQpVkKzFuycHRHbnlrRkFtOVU/view?usp=sharing)

[10/07/2015 (8GB)](https://drive.google.com/file/d/0B9OJGOPr1cO9WHo0aTcwZmhqcG8/view?usp=sharing)

## Starting Coderbot manually
To start coderbot I recommend starting a new screen (run `screen bash`) and running `sudo ~/coderbot/init.py`. If for some reason coderbot can’t start then the reason should be reported in the terminal. If coderbot is running successfully it should say “have a nice day ;)”.

## Coderbot Service (Daemon)
A service or daemon is a program that runs in the background and often starts when the system boots. When we're happy that our system can run reliably this is how it will start itself when the robot is switched on. The coderbot daemon will not print errors in the terminal but some information is logged in `~/coderbot/logs/`.

The script that starts the daemon on boot is located at `/etc/init.d/coderbot` and a copy of this script is in the repository at `~/coderbot/scripts/coderbot`.  Search online for how to manage/start/stop daemon services.

## Coderbot Network Configuration
Currently and by default the coderbot website is at the following address: 10.0.0.1:8080 on a private Wi-Fi LAN (username and password is 'coderbot'). The network is provided by the Pi (provided a Wi-Fi USB dongle is plugged in) using [hostapd and dnsmasq](https://github.com/CoderBotOrg/coderbot/wiki/Wi-Fi). 

We plan to change the network configuration to allow access to the coderbot website for each pi via the internet: https://github.com/explosivose/coderbot_lboro/issues/3

## Network Security
I'm not sure whether an exploit to this framework exists where an attacker could send their own custom translated python code to the pi instead. This would be an issue if the system was on the internet, and could be mitigated by writing a login system in Flask. 

# Extending Coderbot

## Custom Blockly Blocks
Custom Blockly Blocks are easily created using the [Block Factory](https://developers.google.com/blockly/custom-blocks/block-factory). Since we have complete control over the Python translation for a custom block, we can pretty much create a block to do anything you want. 

### Block definitions and code translations
Coderbot includes some custom blocks for controlling and accessing the raspberry pi camera, and driving pwm outputs for servos or motors. The definition for these blocks is in [`blocks.js`](https://github.com/explosivose/coderbot_lboro/blob/master/static/js/blockly/blocks.js)

Note that a custom block has two important javascript components to it: the block definition (`Blockly.Blocks['group_function']`) that defines the block interface, color, etc. and the block code translation (`Blockly.Python['group_function']`) which returns the Python code translation for that block. The scope of the translated Python code seems to be the same as [`program.py`](https://github.com/explosivose/coderbot_lboro/blob/master/program.py) i.e. any libraries and functions available this file are also available to any translated python code. 

### Example

In this example we look at all how coderbot custom blocks are implemented.

This first statement is the block definition in JavaScript and includes block formatting information, labels, and other things that are covered in the [Blockly documentation](https://developers.google.com/blockly/custom-blocks/defining-blocks). 

    Blockly.Blocks['coderbot_armRaise'] = {
      /**
         * Block for armRaise function.
         * @this Blockly.Block
         */
      init: function() {
        this.setHelpUrl(Blockly.Msg.CODERBOT_ARM_RAISE_HELPURL);
        this.setColour(290);
        var di = this.appendDummyInput()    
        if (CODERBOT_PROG_LEVEL.indexOf("basic")>=0) {
          di.appendField(new Blockly.FieldImage('/images/blocks/arm_raise.png', 32, 32, '*'));
        } else {
          di.appendField(Blockly.Msg.CODERBOT_ARM_RAISE)
        }
        this.setPreviousStatement(true);
        this.setNextStatement(true);
        this.setTooltip('Coderbot_armRaiseTooltip');
      }
    };

The `Blockly.Msg` variables above are initialised in `bot_en.js` or `en.js`. They're localisation strings so that this program can be easily translated for users that speak different languages (also see `bot_it.js` and `it.js`). 

    Blockly.JavaScript['coderbot_armRaise'] = function(block) {
      // Generate JavaScript for raising the arm
      return 'get_bot().servo3(' + CODERBOT_ARM_ANGLE_RAISED + ');\n';
    };

    Blockly.Python['coderbot_armRaise'] = function(block) {
      // Generate Python code for raising the arm
      return 'get_bot().servo3(' + CODERBOT_ARM_ANGLE_RAISED + ')\n';
    };

In the code translation for `coderbot_armRaise` there is reference to `CODERBOT_ARM_ANGLE_RAISED` which is a variable whose value is set in the [`config_params.html`](https://github.com/explosivose/coderbot_lboro/blob/master/templates/config_params.html) webpage template. At runtime the template values are replaced with config values which are stored in [`coderbot.cfg`](https://github.com/explosivose/coderbot_lboro/blob/master/coderbot.cfg). So any new variable you wish to add to a custom block and store in coderbot.cfg needs to be added in these files also. 

### Adding a custom block to Blockly 
The layout of the library of blocks is defined in a number of XML files like [`coderbot_std.xml`](https://github.com/explosivose/coderbot_lboro/blob/master/templates/blocks_std.xml). Each XML file corresponds to a different 'coderbot runlevel' which basically restricts the library of blocks displayed based on a setting in `coderbot.cfg`. The arm raise and lower blocks feature in all of these XML files. 