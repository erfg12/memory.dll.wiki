This "for loop" below will write an array of 0xFF (255) 17 bytes long.

    for (int i = 0; i < 17; i++)
    {
        MemLib.writeMove("0x12345678", "byte", "255", i);
    }

Otherwise to write a specific array of bytes, first we make the array, then we loop through it with foreach.

    string[] ourArray = new string[5]{ "0x64", "0x34", "0x56", "0x32", "0x65" };
    int i = 0;
    foreach (string oA in ourArray)
    {
        MemLib.writeMove("0x12345678", "byte", oA, i);
        i++;
    }