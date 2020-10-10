## Add Memory.dll
1. Compile Memory.dll and add reference to it. `Project > Add Reference`. 
2. Add the NuGet package [System.Security.Principal.Windows](https://www.nuget.org/packages/system.security.principal.windows/).
3. [Raise application privileges to administrative level.](https://github.com/erfg12/memory.dll/wiki/Administrative-Privileges).
4. Make sure your project trainer matches your game's platform. If you need x64, uncheck prefer 32bit when using `Any CPU`.

    _Example: x86 game = x86 trainer, x64 game = x64 trainer._

## Building Our Trainer

Place Imports statement above Public Class.
```vb.net
Imports Memory
```
Create a namespace for Mem in your class.
```vb.net
Dim m As New Memory.Mem
```

Next, open the game's process with Openprocess() and locate the process ID with getProcIDFromName(). You can find the game name with Task Manager in the Details tab. 

_**Example**: World of Warcraft is WoW, just remove the .exe from the name._
```vb.net
m.OpenProcess("GAME_NAME")
```

You can now [read](https://github.com/erfg12/memory.dll/wiki/Read-Memory-Functions) and [write](https://github.com/erfg12/memory.dll/wiki/writeMemory()) to addresses with all the other functions!

![](https://erfg12.github.io/memory.dll/nugest_browse.png)

![](https://erfg12.github.io/memory.dll/processes.png)

![](https://erfg12.github.io/memory.dll/vbdotnet_starting.PNG)