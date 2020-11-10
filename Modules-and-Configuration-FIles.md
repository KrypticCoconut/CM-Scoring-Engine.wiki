### What are modules?
modules are basically functions which take parameters from the conf file and calculate if the vuln is fixed/points should be given (like one of the default modules takes a command and if the output is the result variable defined in the conf file, it will give points), you can decide which module you wanna use for a question or make ur own, The module's inputs are defined in the conf file.

### How do I add modules
We can add modules in the config.ini file

a very simple example would be 
```
[CleanHistory]
Function = IfOutputIsqualTo
Type = Multi
description = Cleaned history
points = 20
commands = echo hi,echo hi
result = hi\n
```


