Coderbot_Lboro has 2 connection modes, Client and AP. Client means connecting via a router, and AP means the pi creates a WIFI hotspot which you can connect to.

By default coderbot should look for the network defined in `/etc/network/interfaces_hub`, and if it dosnt connect will then make a hotspot with the properties defined in `/etc/hostapd/hostapd.conf`