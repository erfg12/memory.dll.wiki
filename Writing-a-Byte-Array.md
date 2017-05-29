This "for loop" below will write an array of 0xFF (255) 17 bytes long.

    for (int i = 0; i < 17; i++)
    {
        MemLib.writeMove("test1", "byte", "255", i, codeFile);
    }