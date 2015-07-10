## Coderbot Network Configuration
Currently and by default the coderbot website is at the following address: 10.0.0.1:8080 on a private Wi-Fi LAN (username and password is 'coderbot'). The network is provided by the Pi (provided a Wi-Fi USB dongle is plugged in) using [hostapd and dnsmasq](https://github.com/CoderBotOrg/coderbot/wiki/Wi-Fi). 

We plan to change the network configuration to allow access to the coderbot website for each pi via the internet: https://github.com/explosivose/coderbot_lboro/issues/3

## Network Security
I'm not sure whether an exploit to this framework exists where an attacker could send their own custom translated python code to the pi instead. This would be an issue if the system was on the internet, and could be mitigated by writing a login system in Flask. 