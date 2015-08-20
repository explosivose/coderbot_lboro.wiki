## Installing Coderbot
Installing from scratch is covered [here](https://github.com/CoderBotOrg/coderbot/wiki/Setting-up-Raspberry-PI). Some of the scripts required are located in `~/coderbot/scripts/` and don't need to be re-created.

## Additional steps
These are steps needed by the changes specific to lboro coderbot

replace `/etc/network/interfaces` with `coderbot_lboro/scripts/etc/network/interfaces_hub`

copy `coderbot_lboro/scripts/etc/network/interfaces_cli` to `/etc/network/interfaces_cli`

copy `coderbot_lboro/scripts/etc/init.d/coderbot` to '/etc/init.d/coderbot`

replace `/etc/rc.local` with `coderbot_lboro/scripts/etc/rc.local`

### SD Card Images
[26/06/2015 (16GB)](https://drive.google.com/file/d/0B8iQpVkKzFuycHRHbnlrRkFtOVU/view?usp=sharing)

[22/07/2015 (7.2GB)](https://drive.google.com/file/d/0B9OJGOPr1cO9bUNvZlB3VG13d0U/view?usp=sharing)

[19/08/2015 (7.2GB)](https://drive.google.com/file/d/0B9OJGOPr1cO9cVhtWTBEYVU4QWs/view?usp=sharing)