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
m.OpenProcess(m.getProcIDFromName("GAME_NAME"))
```

You can now [read](https://github.com/erfg12/memory.dll/wiki/Read-Memory-Functions) and [write](https://github.com/erfg12/memory.dll/wiki/writeMemory()) to addresses with all the other functions!