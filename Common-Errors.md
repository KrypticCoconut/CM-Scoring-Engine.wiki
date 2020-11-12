### The name org.freedesktop.Notifications was not provided by any .service files


You might come across this when testing your config
This is because the program couldn't find your user's dbus address and stuff - likely because you ran it as sudo
Exporting should in their work but it doesn't, so we simply using dunst `sudo apt-get install dunst`

