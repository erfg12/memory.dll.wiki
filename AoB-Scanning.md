### Cheat Engine Example:

![](https://i.imgur.com/DqNarPP.png)

Let's say you Browse Memory in Cheat Engine and you're looking for this array of bytes (AoB)...

> ?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B

### AoBScan() Structures

```csharp
/// <param name="search">array of bytes to search for, OR your ini code label.</param>
/// <param name="writable">Include writable addresses in scan</param>
/// <param name="executable">Include executable addresses in scan</param>
/// <param name="file">ini file (OPTIONAL)</param>
/// <returns>IEnumerable of all addresses found.</returns>
public async Task<IEnumerable<long>> AoBScan(string search, bool writable = false, bool executable = true, string file = "")
```
```csharp
/// <param name="start">Your starting address.</param>
/// <param name="end">ending address</param>
/// <param name="search">array of bytes to search for, OR your ini code label.</param>
/// <param name="file">ini file (OPTIONAL)</param>
/// <param name="writable">Include writable addresses in scan</param>
/// <param name="executable">Include executable addresses in scan</param>
/// <returns>IEnumerable of all addresses found.</returns>
public async Task<IEnumerable<long>> AoBScan(long start, long end, string search, bool writable = false, bool executable = true, string file = "")
```
### AoBScan() Usage

Here's an example of AoB Scanning in C# using Memory.dll...

```csharp
long myAoBScan = (await MemLib.AoBScan("?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00")).FirstOrDefault();
```
This would let us scan, looking for the above array of bytes and return the address.

If you plan on using an ini file, our INI file code would look like this...

> mySigScan=?? ?? ?? ?5 ?? ?? 5? 00 ?? 00 00 00 ?? 00 50 00 4B 00 50 00 4B

and our function would be...
```csharp
long myAoBScan = (await MemLib.AoBScan("mySigScan", false, true, codeFile)).FirstOrDefault();
```