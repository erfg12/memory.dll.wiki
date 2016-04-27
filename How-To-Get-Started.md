Use Visual Studios .net to start on your Windows PC with the C# language.

Create a new project (Windows Form Application, WPF Application or Console Application, etc).

Right click on the project, click Add > Reference... > Browse... (select memory.dll) > Press OK button.

You should now see memory.dll in the refrences tree to the right on the Solution Explorer.

Open the application's code view and add this to the very top of the code.

    using Memory;

Inside your namespace > class brackets add the following. Replace codes.ini with your own codes file name. If you don't want to read your codes from a .ini file you do not have to create the codeFile string.

    public string codeFile = Application.StartupPath + @"\codes.ini";
    public Mem MemLib = new Mem();

Now open the process for read/write using the following code in whichever function you want. If this is your first time using this dll and you want to test if it works, I recommend placing this in the Form1_Load function.

    int gameProcId = MemLib.getProcIDFromName("NAME_OF_PROCESS_HERE");

    if (gameProcId != 0)
    {
    MemLib.OpenGameProcess(gameProcId);
    }

Now you can read or write to a specific memory pointer/offset using the external memory library.
Example of how to write an integer of 1 to the godMode pointer in the codeFile.

    MemLib.writeMemory("godMode", "int", "1", codeFile);

If you are not using an ini file, here is another example of the same code:

    MemLib.writeMemory("0x00564358,0x78,0x86", "int", "1");

Example of how to read an integer from memory's pointer/offset.

    MemLib.readInt("noClip", codeFile);

If you are not using an ini file, here is another example of the same code:

    MemLib.readInt("0x00566666,0x74");

If you are making an ini file to hold all your codes in, [use the INI example page](https://github.com/erfg12/memory.dll/wiki/Writing-a-code-INI-file).

For more examples, please see the projects listed below.

* https://github.com/erfg12/EQTrainer
* https://github.com/erfg12/Game-Trainers