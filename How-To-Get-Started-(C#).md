First, open Visual Studio and create a new C# application (Win Forms, Console or WPF).

Adjust your Target framework to ".NET Framework 4.7.1". (Project > Properties > Application)

Click Projects _(top tab)_ > Manage NuGet Packages... > Browse _(top tab)_ > Search for memory.dll

Open the application's code view and add this to the very top of the code.

    using Memory;

Inside your namespace > class brackets add the following.

    public Mem MemLib = new Mem();

[Raise application privileges to administrative level.](https://github.com/erfg12/memory.dll/wiki/Administrative-Privileges)

Now open the process for read/write using the following code in whichever function you want. 

Use [Task Manager](https://www.digitalcitizen.life/sites/default/files/img/apps_64bit/32vs64bit2.png) > [Details](https://www.digitalcitizen.life/sites/default/files/img/apps_64bit/32vs64bit3.png) to find the specific GAME_NAME. Example: World of Warcraft is WoW.

    MemLib.OpenProcess("GAME_NAME");

Now you can read or write to a specific memory pointer/offset using the external memory library.

For more examples, please see the projects or video tutorial listed below.

https://www.youtube.com/watch?v=OKJsbDDh5CE

* https://github.com/erfg12/Game-Trainers

![https://erfg12.github.io/memory.dll/nugest_browse.png](https://erfg12.github.io/memory.dll/nugest_browse.png)

![https://erfg12.github.io/memory.dll/processes.png](https://erfg12.github.io/memory.dll/processes.png)

![https://erfg12.github.io/memory.dll/implementation.png](https://erfg12.github.io/memory.dll/implementation.png)