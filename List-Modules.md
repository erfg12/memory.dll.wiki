If you want to list all the modules available in the game, here is some example code.

The modules are stored in `modules(key, value);` dictionary.

    StringBuilder sb = new StringBuilder();
    foreach (var item in MemLib.modules)
    {
        sb.AppendFormat("{0} - {1}{2}", item.Key, item.Value, Environment.NewLine);
    }
    string result = sb.ToString().TrimEnd();
    MessageBox.Show(result);