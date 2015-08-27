### getProcIDFromName(string)
- Find a program's process ID via a name. Use task manager to find this.

_EXAMPLE:_ getProcIDFromName("iw4sp");

### OpenGameProcess(int)
- Open a program's process by the process ID. Use getProcIDFromName to help find this as process IDs change.

### ThreadStartClient(object)
- An experimental function that creates a pipe between your program and the opened process to communicate through. This is used to trigger injected functions. Not for beginners.

### RemoveSpecialCharacters(string)
- Removes anything from a string that is not a character or a number. This includes spaces!

### writeMemory(string code, string file, string type, string write)
- Write to pointer/offset.

_EXAMPLE:_ MemLib.writeMemory("godMode", codeFile, "int", "1");

### readMemory
- Currently re-writing code for easier reading...

### InjectDLL(String strDLLName)
- Inject a dll file in to the process. Only used to trigger internal functions. Not for beginners.

