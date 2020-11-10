So in CM-Engine, you can make questions/vulns and the scoring engine calculates if the vuln is fixed by using modules, this all is declared in the config.ini file, the modules have inputs which is also in the config.ini file, you can also create your own module

The various python files have these tasks:
```
MainEngine.py - This is the main engine, it takes the input from the configuration files and runs the modules etc and edits the HTML file
IfElseFuncs.py - This is where the modules are declared
config.ini - This is where your questions are declared, what is the vuln name, how many points it gives, what module to use etc
index.html - this is the HTML file that shows the score and all
```

Continue to the [Modules-and-Configuration-FIles](https://github.com/PineMaster/CM-Scoring-Engine/wiki/Modules-and-Configuration-FIles) page to learn more about how to edit config files and modules to add questions and vulns