First, open Visual Studio and create a new VB.Net application (Win Forms, Console or WPF).

Adjust your Target framework to ".NET Framework 4.7.1". (Project > Properties > Application)

Click Projects _(top menu item)_ > Manage NuGet Packages... > Browse _(top menu item)_ > Search for memory.dll

Place Imports statement above Public Class.
```vb.net
Imports Memory
```
Create a namespace for Mem in your class.
```vb.net
Dim m As New Memory.Mem
```

Then, [Raise app privileges to administrative level.](https://github.com/erfg12/memory.dll/wiki/Administrative-Privileges)

Next, open the game's process with Openprocess() and locate the process ID with getProcIDFromName(). You can find the game name with Task Manager in the Details tab. 

_**Example**: World of Warcraft is WoW, just remove the .exe from the name._
```vb.net
m.OpenProcess("GAME_NAME")
```

You can now [read](https://github.com/erfg12/memory.dll/wiki/Read-Memory-Functions) and [write](https://github.com/erfg12/memory.dll/wiki/writeMemory()) to addresses with all the other functions!

![](https://erfg12.github.io/memory.dll/nugest_browse.png)

![](https://erfg12.github.io/memory.dll/processes.png)

![](https://erfg12.github.io/memory.dll/vbdotnet_starting.PNG)