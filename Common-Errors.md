### The name org.freedesktop.Notifications was not provided by any .service files


You might come across this when testing your config
This is because the program couldn't find your user's dbus address - likely because you ran it as sudo
Exporting should in their work but it doesn't, so we simply using dunst `sudo apt-get install dunst`

### GLib.Error: g-io-error-quark: The connection is closed (18)

dbus isn't working correctly - isn't resolved yet, I'm not sure how to fix this - reinstall maybe idk
https://stackoverflow.com/questions/53851945/pydbus-reconnection-after-target-is-rebooted