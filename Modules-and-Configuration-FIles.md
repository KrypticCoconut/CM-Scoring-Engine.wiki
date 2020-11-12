### What are modules?
modules are basically functions which take parameters from the conf file and calculate if the vuln is fixed/points should be given (like one of the default modules takes a command and if the output is the result variable defined in the conf file, it will give points), you can decide which module you wanna use for a question or make ur own, The module's inputs are defined in the conf file.

### How do I add modules
We can add modules in the config.ini file

a very simple example of a config file would be 
```
[CleanHistory]
Function = IfOutputIsqualTo
Type = Single
description = Cleaned history
points = 20
commands = echo hi
result = hi\n
```
lets disect this config file

`[CleanHistory]` is the name of the vuln or a section, this would be displayed on the HTML file

`Function = IfOutputIsqualTo` is the module, this function takes the inputs `type, commands and results`, what this function takes is, a command (`commands` parameter in the config), a result, the result is what the command output should be, so if the command output = result, it gives the points, the `Type` param is a bit more complex, it describes how many commands it should take - more of that in the next page
At face value this might seem pretty useless but you can use it to check if a fileperm has been altered or is there a file in dir etc
The command here is `echo hi` and the result is `hi\n` so it will always be true

**all of the sections need to have a description and point input, the program will give a error without them**

`description` is the description of the vuln

`points` is the points given on completion

All things combined, when we run the `MainEngine.py` by `python3 MainEngine.py`  *Dont use sudo btw
we get this in our HTML file![](https://i.imgur.com/ZnUNZ7Q.png)


As we expect, 20 total points can be gained and we gained those, the negative are when you make the points a negative value and the extra is when the points gained from question are 0

You can add more sections to this and make a practice image :D


Next is all the default modules I have build right now