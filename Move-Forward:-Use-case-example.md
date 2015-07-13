This document outlines what happens when a user opens the control page and uses the forward button. 


### Open the control page 

1. Flask-Babel (the python webserver) prepares the template `control.html` by replacing any `{%` `%}` tagged elements with valid HTML. This includes config data and natural language translations. 
1. The page is sent to the client web browser and rendered on their screen (including the button with the id `id="b_forward"`). 
1. JavaScript code is tied to elements in the page `$(document).on("pagecreate",'#page-control', function(event) {}` as defined in [`control.js`](https://github.com/explosivose/coderbot_lboro/blob/master/static/js/control.js)
1. For the button with `id="b_forward"` (and with a browser on a touch-capable device) the following JavaScript code events are attached when the page loads: 

		$('#b_forward')
	  	.on("touchstart", function (){bot.move(CODERBOT_CTRL_FW_SPEED,CODERBOT_CTRL_FW_ELAPSE);})
	  	.on("touchend", function (){bot.stop();});

### Touch the forward button

1. The `"touchstart"` event is fired and the anonymous function above is triggered. The function executes `bot.move()` referring to an object called `bot` which is initialized at the top of the file [`control.js`](https://github.com/explosivose/coderbot_lboro/blob/master/static/js/control.js#L1). 

2. The object bot is of type Coderbot whose definition is found in [`coderbot.js`](https://github.com/explosivose/coderbot_lboro/blob/master/static/js/coderbot.js). The function `bot.move`, the one called on "touchstart", actually translates to `CoderBot.prototype.move = function(speed, amount) {...}` which refers to `this.command()`, or `CoderBot.prototype.command = function(cmd, param1, param2) {...}`.

3. In the `command()` function definition, the line `$.ajax({url: this.url, data: data, async: true, type: "GET"});` executes a python function on the server in [`main.py`](https://github.com/explosivose/coderbot_lboro/blob/master/main.py). The function that handles this kind of request is called `handle_bot()`. Recall that the parameters send with this request were move, speed and elapse. 

    
    def handle_bot():
        cmd = request.args.get('cmd')
        param1 = request.args.get('param1')
        param2 = request.args.get('param2')

        if cmd == "move":
            bot.move(speed=int(param1), elapse=float(param2))

4. `handle_bot()` results in execution of `bot.move(speed=int(param1), elapse=float(param2))`. Note that when the server was started via `run_server()` in `main.py` the object `bot` was initialized. 

5. The definition for `bot_move()` is located in [`coderbot.py`](https://github.com/explosivose/coderbot_lboro/blob/master/coderbot.py) and finally results in servo actuation. 