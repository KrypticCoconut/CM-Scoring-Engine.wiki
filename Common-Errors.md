### The name org.freedesktop.Notifications was not provided by any .service files


You might come across this when testing your config
This is because the program couldn't find your user's dbus address - likely because you ran it as sudo
This is a tricky problem to solve because we can really use ```sudo export...``` (we can do that but with sudo su) so basically you can 2 choices do ```sudo su``` and start testing, otherwise change the file permissions and use non sudo for testing, I don't recc the `sudo su` so I won't document it here but yeah use normal `python3 MainEngine.py`

### GLib.Error: g-io-error-quark: The connection is closed (18)

dbus isn't working correctly - isn't resolved yet, I'm not sure how to fix this - reinstall maybe idk
https://stackoverflow.com/questions/53851945/pydbus-reconnection-after-target-is-rebooted