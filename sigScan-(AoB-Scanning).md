Let's say you Browse Memory in Cheat Engine and you're looking for this array of bytes (AoB)...

> ?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B

### AoBScan() Structure

`AoBScan(string start, Int64 length, string search, string file = "")`

### AoBScan() Usage

Here's an example of AoB Scanning in C# using Memory.dll...

`MemLib.AoBScan("0x00000000", 0x70000000, "mySigScan", codeFile);`

or without an ini file, it will look like this...

`MemLib.AoBScan("0x00000000", 0x70000000, "?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B");`

This would let us scan, looking for the above array of bytes.

AoBScan will return the address of the found scan location.

If you plan on using an ini file, our INI file code would look like this...

`mySigScan=?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B`

and our function would be...

`MemLib.AoBScan("0x00000000", 0x70000000, "mySigScan", codeFile);`

The function structure is `Task<Int64> AoBScan(int start, int length, string code, string file)`

## Complete Code Example (read float value)
    //Example: find address by AoB scan between 0x0D000000 and 0x20000000 and return float value.
    IntPtr myAddress = MemLib.AoBScan("0x0D000000", 0x12000000, "?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B").Result;
    float myValue = readFloat("0x"+myAddress.ToString("x8"));
    MessageBox.Show(myValue.ToString());

Please note that this function uses task parallelism. That means it will use all available threads on your CPU and max out your CPU usage in order to search as quickly as possible for that array of bytes in the target process. The more threads you have available, the faster the resulting address will return.

### Example: Scanning the entire main module

MemLib.AoBScan("base",m.procs.MainModule.ModuleMemorySize,"?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B").Result;