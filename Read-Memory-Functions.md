Version 1.0.3 adds isString boolean to all functions. If this is set to TRUE, you can substitute file for a code string.

**float readFloat(string code, string file, bool isString = false)**
- Read a float value. This can be a decimal or double too.

**float readPFloat(UIntPtr address, string code, string file, bool isString = false)**
- Read a float value from a pointer to the next offset value. Good for reading specific locations from a function within the program's process.

**string readString(string code, string file, bool isString = false)**
- Read a string value.

**string readPString(UIntPtr address, string code, string file, bool isString = false)**
- Read a string value from a pointer to the next offset value. Good for reading specific locations from a function within the program's process.

**int readInt(string code, string file, bool isString = false)**
- Read an integer value.

**int readPInt(UIntPtr address, string code, string file, bool isString = false)**
- Read an integer value from a pointer to the next offset value. Good for reading specific locations from a function within the program's process.

**int readIntMove(string code, string file, int moveQty, bool isString = false)**
- Read integer value, and move a specific quantity to the right. Good for reading arrays. Use this within a loop statement.

_Example of an int:_ –2147483648 to 2147483647 

**uint readUInt(string code, string file, bool isString = false)**
- Read a UInteger value.

**ulong readUIntMove(string code, string file, int moveQty, bool isString = false)**
- Read Uinteger value, and move a specific quantity to the right. Good for reading arrays. Use this within a loop statement.

_Example of a uint:_ 0 to 4294967295

**int read2ByteMove(string code, string file, int moveQty, bool isString = false)**
- Read a 2 byte value, and move a specific quantity to the right. Good for reading arrays. Use this within a loop statement.

**int read2Byte(string code, string file, bool isString = false)**
- Read a 2 byte value.

**int readByte(string code, string file, bool isString = false)**
- Read a 1 byte value.

**int readPByte(UIntPtr address, string code, string file, bool isString = false)**
- Read a 1 byte value from a pointer to the next offset value. Good for reading specific locations from a function within the program's process.

**int readUIntPtr(UIntPtr code)**
- Read an integer value from a pointer that is not stored in a file.