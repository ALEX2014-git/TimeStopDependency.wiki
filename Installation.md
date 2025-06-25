Quick guide with the process of installing [TimeStopDependency](https://github.com/ALEX2014-git/TimeStopDependency) library. 

1. Get yourself up to date version of TimeStopDependency's DLL.
You can either get it from [releases](https://github.com/ALEX2014-git/TimeStopDependency/releases) or copy it from mod's folder in your Steam directory.
2. Reference the DLL file in your IDE.
It's the same process that you go through in order to reference game's DLLs.
3. At this point you already should have ability to work with API, but you will need to add TimeStopDependency mod as dependency to your plugin.
Do it by specifying whenever it has to be soft or hard dependency like so
```cs
[BepInDependency(TimeStopDependency.TimeStopDependency.PLUGIN_GUID, BepInDependency.DependencyFlags.HardDependency)]
```
```cs
[BepInDependency(TimeStopDependency.TimeStopDependency.PLUGIN_GUID, BepInDependency.DependencyFlags.SoftDependency)]
```
