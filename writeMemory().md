    bool writeMemory(string code, string type, string write, string file = "")

**code** = address, module + pointer + offset, module + offset or label in INI file.

**type** = byte, bytes, float, int, string, long.

**write** = must be in string format, but you can write whatever as long as the type is set.

**file** = can be blank if write/read from address. Otherwise, use a path/file string.

#### Write byte
    MemLib.writeMemory("0x006163DB","byte", "0xEB");

#### Write bytes
    MemLib.writeMemory("0x006163DB","bytes", "0xEB 0xF9");

#### Write float
    MemLib.writeMemory("0x006163DB", "float", "50.55");

#### Write integer
    MemLib.writeMemory("0x006163DB", "int", "100");

#### Write string
    MemLib.writeMemory("0x006163DB", "string", "This is a test");

#### Write long
    MemLib.writeMemory("0x006163DB", "long", "0x012345678910");

### EXAMPLE INI FILE 
> codes.ini

    health=game.exe+0x006163DB,0x455,0x54,0xC455

> C# code

    MemLib.writeMemory("health", "int", "100", "codes.ini");

### EXAMPLE MODULE+POINTER+OFFSET+OFFSET+OFFSET 
    MemLib.writeMemory("game.exe+0x006163DB,0x455,0x54,0xC455", "int", "100");

[writing an ini file](https://github.com/erfg12/memory.dll/wiki/Writing-a-code-INI-file)