We will use C# to make the named pipe server, and C++ to make our named pipe client. This will let us trigger internal functions within the game whenever we want via C# functions.

First, [make your C++ DLL](https://github.com/erfg12/memory.dll/wiki/Make-a-Named-Pipe-DLL-(Cplusplus)).

Then, we use our C# code to send the "warp" command through the named pipe to trigger our game's internal function.

> C# Code

    Thread ClientThread = new Thread(() => NewThreadStartClient("warp"));
    ClientThread.Start();

If you prefer a more safe, temporary DLL injection method, [read this wiki article](https://github.com/erfg12/memory.dll/wiki/Inject-a-temporary-DLL-(CPlusPlus)).