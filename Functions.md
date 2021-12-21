Class: HubManager

Initialization:

First you need to connect the library in the "Links". After you have attached it to the project. Initialize with

(where all libraries are connected)

`using INIManager;`

Next, we initialize the library as an object.

`HubManager name = new HubManager(@"\path\to\file.ini");`

Example:

`HubManager settings = new HubManager(Application.StartupPath + @"\common\settings.ini");`

Functions in the lib:

`GetString(string section, string key)` - get a string. Example: `settings.GetString("main", "nick");`

`WriteString(string section, string key, string value)` - write a string. Example: `settings.WriteString("main", "nick", "Sharp_Macalister");`