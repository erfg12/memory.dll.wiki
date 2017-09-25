First, open Visual Studio and create a new C# application (Win Forms, Console or WPF).

Click Projects _(top tab)_ > Manage NuGet Packages... > Browse _(top tab)_ > Search for memory.dll

Open the application's code view and add this to the very top of the code.

    using Memory;

Inside your namespace > class brackets add the following.

    public Mem MemLib = new Mem();

[Raise application privileges to administrative level.](https://github.com/erfg12/memory.dll/wiki/Administrative-Privileges)

Now open the process for read/write using the following code in whichever function you want. 

Use Task Manager > Details to find the specific GAME_NAME. Example: World of Warcraft is WoW (WoW.exe without the .exe)

    MemLib.OpenProcess(MemLib.getProcIDFromName("GAME_NAME"));

Now you can read or write to a specific memory pointer/offset using the external memory library.

For more examples, please see the projects listed below.

* https://github.com/erfg12/Game-Trainers