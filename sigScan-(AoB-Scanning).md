Let's say you Browse Memory in Cheat Engine and you're looking for this array of bytes (AoB)...

> ?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B

To do a sigScan (AoB Scanning) in C# using Memory.dll we would use the following code...

`MemLib.AoBScan(0x00500000, 0x300000, "mySigScan", codeFile);`

or

`MemLib.AoBScan(0x00500000, 0x300000, "?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B");`

This would let us scan between addresses 0x00500000 and 0x00800000 looking for the above array of bytes.

AoBScan will return the address of the found scan location.

If you plan on using an ini file, our INI file code would look like this...

`mySigScan=?? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B 00 5F 00 73 00 05`

The function is `IntPtr AoBScan(int min, int length, string code, string file)`

## Complete Code Example (read float value)
    //find address by AoB scan, and read float value
    IntPtr myAddress = MemLib.AoBScan(0x00500000, 0x300000, "?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B");
    float myValue = readFloat(myAddress.ToString("x8"));
    MessageBox.Show(myValue.ToString());