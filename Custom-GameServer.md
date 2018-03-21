The Spawner has a "Settings.settings" file where you can configure the spawner's behaviour when started with Visual Studio.
 
When building the Spawner.exe, Visual Studio will create a "Spawner.exe.config" which is basically the same as above.

Inside the config you can define the "ExecutablePath". By default, the Spawner will create another instance of a DarkRiftServer and set its config-file to only load the RoomPlugin.