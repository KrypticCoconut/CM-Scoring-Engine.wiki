| Function name  | Config Inputs | Usage |
| ------------- | ------------- |------------- 
| ReturnTrue  | commands, type                | This takes in the type and command and if the commands return exit code true, this is will give points
| IfOutput  | commands, type                  | This takes in the type and command and if the commands give any output (independent of what their status code is [I'm plugging `or true` after every command param being passed], also sterr doesn't count as output, so even if they exit code 0, their output will be taken), this is will give points
|IfOutputIsqualTo|result, commands, Type      | This takes in a command, a result and a type, if command's output (independent of status code like `IfOutput`) is equal to the result, this will give points
|TrueIfOutputIsqualTo | result, commands, Type| This takes in a command, a result and a type, if command's status code is 1 and the result is equal to the result, this will give points


All of these have a Type Var, the type basically defines how many commands the function has to check for so for example, Type `Single` only has one command but if you have type `Multi`, it will take more than one commands inputs separated by a `,`, no spaces, like `echo first command,echo second command` and the function has to give true for all the commands, if its true for 2 but not for the 3rd, it will return a error, there are 3 total

| Type Name  | Desc | command Example Usage |
| ------------- | ------------- |-------------
| Single | Function has to return true for a single command  | echo hi
| Multi  | Function has to return true for a multiple (more than 1) command  | echo hi,echo bye
| OneOrOther  | Function has to return true for one of the commands |echo hi,echo-bye



These were my prebuild functions I had, you can make your own for example one which takes a file location and check if file exists there, I will make a page on how to make custom function in a bit :D