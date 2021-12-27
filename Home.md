## HDHomeRun Status Monitor
__HDHomeRun Status Monitor__ is ... words.  It does stuff.  Documentation is hard.

## System Requirements
#### Operating System
* Microsoft® Windows® 7 with Service Pack 1
* Microsoft® Windows® 10
* Microsoft® Windows® 11

#### .NET Framework 4 Runtime ([Download .NET Framework 4 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48))
* v4.6.2 - v4.8.0 <sup>1</sup>
> <sup>1</sup> Windows 10 'Anniversary Update' (1607) and all later versions of Windows 10 / Windows 11 include the required .NET Framework 4 runtime support by default as part of the Operating System.

## Current Release
| Operating System | Platform | Version | Link|
| :---: | :---: | :---: | :--- |
| [[images/windows-small.svg]] | 32-bit (x86) | 0.9.2 | [hdhomerunstatusmonitor-0.9.2.8029-x86.msi](https://github.com/djp952/hdhomeruntray/releases/download/0.9.2/hdhomerunstatusmonitor-0.9.2.8029-x86.msi) |
| [[images/windows-small.svg]] | 64-bit (x64) | 0.9.2 | [hdhomerunstatusmonitor-0.9.2.8029-x64.msi](https://github.com/djp952/hdhomeruntray/releases/download/0.9.2/hdhomerunstatusmonitor-0.9.2.8029-x64.msi) |
   
[Release History](https://github.com/djp952/hdhomeruntray/wiki/Release-History)

Work in progress stuff ...

### Tray Icon
The __Tray Icon__ provides a visual representation of the overall status of the HDHomeRun system. The Tray Icon image is periodically refreshed based on the configured __Device Discovery Interval__ (todo: link to settings page when available):

| Windows Light Mode | Windows Dark Mode <sup>1</sup> | System Status Indicator |
| :---: | :---: | :--- |
| [[images/trayicon-gray-dark-64x64.png]] | [[images/trayicon-gray-light-64x64.png]] | HDHomeRun system is __Idle__ |
| [[images/trayicon-green-dark-64x64.png]] | [[images/trayicon-green-light-64x64.png]] | HDHomeRun system is __Active__ |
| [[images/trayicon-red-dark-64x64.png]] | [[images/trayicon-red-light-64x64.png]] | HDHomeRun System is __Active and Recording__ <sup>2</sup>|

> <sup>1</sup> The __Windows Dark Mode__ icon is not applicable to Windows 7 platforms   
> <sup>2</sup> The __Active and Recording__ System Status Indicator is not applicable to HDHomeRun systems that lack a detected __HDHomeRun RECORD__ device   
