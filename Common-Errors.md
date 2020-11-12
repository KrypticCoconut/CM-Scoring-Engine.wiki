### The name org.freedesktop.Notifications was not provided by any .service files


You might come across this when testing your config
This is because the program couldn't find your user's dbus address and stuff - likely because you ran it as sudo
for some reason the default kde and gnoem notif manager doesn't work with sudo on this program, so for now the solution is to use dunst 'sudo apt-get install dunst' but I'm still troubleshooting this bug

