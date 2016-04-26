Let's say you Browse Memory in Cheat Engine and you're looking for this array of bytes (AoB)...

> ?? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B 00 5F 00 73 00 05

To do a sigScan (AoB Scanning) in C# using Memory.dll we would use the following code...

`Mem.SigScan _sigScan = new Mem.SigScan(MemLib.procs, new IntPtr(0x00500000), 0X300000);`

`IntPtr pAddr = _sigScan.FindPattern(new byte[] { 0xFF, 0x00, 0xFF, 0x00, 0x00, 0x00, 0xFF, 0x00, 0x50, 0x00, 0x4B, 0x00, 0x50, 0x00, 0x4B, 0x00, 0x5F, 0x00, 0x73, 0x00, 0x05 }, "?x?xxx?xxxxxxxxxxxxxx", 0);`

This would let us scan between addresses 0x00500000 and 0x00800000 looking for the above array of bytes.

The SigScan function uses the process (we already opened using Memory procs), a starting address and the amount of addresses we will search through to find this AoB. This makes searching very fast compared to other methods.

The FindPattern function uses an array of bytes, masking and an offset.