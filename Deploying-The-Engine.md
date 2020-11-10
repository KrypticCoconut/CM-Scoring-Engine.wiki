One youve made sure your config works by running `sudo python3 MainEngine.py` we can now deploy the thing

You can make a cronjob or a systemd timer for the MainEngine.py so it actually runs the engine, ill be making a cronjob that runs this every you have to edit /etc/crontab and add this line
```
* * * * * root python3 /path/to/MainEngine.py # make sure you use python3 or you will get errors
``` 
This will run it every min

You can also link the html file to the desktop to make it appear on it and thats it!