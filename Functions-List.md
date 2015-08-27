**int getProcIDFromName(string name)**
- Find a program's process ID via a name. Use task manager to find this.

_EXAMPLE:_ getProcIDFromName("iw4sp");

**bool OpenGameProcess(int procID)**
- Open a program's process by the process ID. Use getProcIDFromName to help find this as process IDs change. Returns true on success, returns false on failure.

**void closeProcess()**
- Triggers the CloseHandle function.

**string RemoveSpecialCharacters(string str)**
- Removes anything from a string that is not a character or a number. This includes spaces!

**bool writeMemory(string code, string file, string type, string write)**
- Write to pointer/offset. Returns false on failure, returns true on success.

_EXAMPLE:_ MemLib.writeMemory("godMode", codeFile, "int", "1");

**Read Memory**
- There are lots of different functions to use to read memory. Use this wiki page https://github.com/erfg12/memory.dll/wiki/Read-Memory-Functions

**InjectDLL(String strDLLName)**
- Inject a dll file in to the process. Only used to trigger internal functions. Not for beginners.

**ThreadStartClient(object obj)**
- An experimental function that creates a pipe between your program and the opened process to communicate through. This is used to trigger injected functions. Not for beginners.

**string LoadCode(string name, string file)**
- Read the value in the .ini code file. So, for example if your code file has SomeLabel=SomeCode

    MemLib.LoadCode("SomeLabel", Application.StartupPath + @"\codes.ini");

Would return:

    SomeCode