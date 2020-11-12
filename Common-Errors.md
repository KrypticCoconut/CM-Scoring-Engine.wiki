### The name org.freedesktop.Notifications was not provided by any .service files


You might come across this when testing your config
This is because the program couldn't find your user's dbus address - likely because you ran it as sudo, just export your user's dbus and stuff and then use it with sudo

```
sudo export XAUTHORITY=/run/user/<userid>/gdm/Xauthority && export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/<userid>/bus && export DISPLAY=:0 && sudo python3 /home/krypt/CM-Scoring-Engine/MainEngine.py
```

replace the <userid> with the user id of the user you are testing on