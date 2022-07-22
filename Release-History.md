**[Build 8237 - v1.1.0 (2022.07.21)](https://github.com/djp952/hdhomeruntray/releases/tag/1.1.0)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/67)   
* Fix Task Manager Startup tab showing "Program" as the application path (__[Issue 65](https://github.com/djp952/hdhomeruntray/issues/65)__)
* Make RECORD engine available storage space indicator dynamic (__[Issue 66](https://github.com/djp952/hdhomeruntray/issues/66)__)
    
**[Build 8113 - v1.0.0 (2022.03.19)](https://github.com/djp952/hdhomeruntray/releases/tag/1.0.0)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/63)   
* Fix transparent background problem on Windows 11 (__[Issue 56](https://github.com/djp952/hdhomeruntray/issues/56)__)
* Add hidden ShowTunerTools option and associated controls (__[Issue 60](https://github.com/djp952/hdhomeruntray/issues/60)__)
* Fix decoding of UTF-8 encoded channel names from libhdhomerun strings (__[Issue 61](https://github.com/djp952/hdhomeruntray/issues/61)__)
* Fix unhandled exception when a JSON query task is cancelled (__[Issue 60](https://github.com/djp952/hdhomeruntray/issues/60)__)
      
**[Build 8098 - v0.9.9 (2022.03.04)](https://github.com/djp952/hdhomeruntray/releases/tag/0.9.9)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/59)   
* Final Public Beta
* Update libhdhomerun to v20220203 (__[Issue 25](https://github.com/djp952/hdhomeruntray/issues/25)__)
* Ensure PopupForm is activated when shown to try and ensure the deactivate event will fire (__[Issue 51](https://github.com/djp952/hdhomeruntray/issues/51)__)
* Fix tray icon not coming back after events that recreate the taskbar (__[Issue 48](https://github.com/djp952/hdhomeruntray/issues/48)__)
* Rename and reorder settings to expected final strings
* Use a FixedToolWindow border for forms on Windows 10 (__[Issue 54](https://github.com/djp952/hdhomeruntray/issues/54)__)
* Fix window placement and alignment behaviors for top, right, and left aligned taskbars (__[Issue 44](https://github.com/djp952/hdhomeruntray/issues/44)__)
      
**[Build 8046 - v0.9.4 (2022.01.11)](https://github.com/djp952/hdhomeruntray/releases/tag/0.9.4)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/50)   
* Public Beta 4
* Fix MSI installer background being primarily black in color on Windows 7 (__[Issue 45](https://github.com/djp952/hdhomeruntray/issues/45)__)
* Fix tray icon 'theme' (white/black) when Windows is configured for High Contrast Mode (__[Issue 43](https://github.com/djp952/hdhomeruntray/issues/43)__)
* Implement accessible device status color set to support users with color vision deficiency (__[Issue 42](https://github.com/djp952/hdhomeruntray/issues/42)__)
* Implement Dark Mode theme for the application (__[Issue 4](https://github.com/djp952/hdhomeruntray/issues/4)__)
* Fix ampersand escaping for channel and program names (__[Issue 41](https://github.com/djp952/hdhomeruntray/issues/41)__)
   
**[Build 8039 - v0.9.3 (2022.01.04)](https://github.com/djp952/hdhomeruntray/releases/tag/0.9.3)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/40)   
* Public Beta 3
* Fix problem with tray icon becoming unresponsive after sleep/wake (__[Issue 25](https://github.com/djp952/hdhomeruntray/issues/25)__)
* Implement checkbox on setup finish page to optionally launch the application (__[Issue 38](https://github.com/djp952/hdhomeruntray/issues/38)__)
* Reduce the number of times CreateGraphics() is called, it was accounting for 5% of the total execution time
* Remove erroneous Debug.WriteLine() artifact from prior testing efforts
* Update build tools dependency (__[Issue 34](https://github.com/djp952/hdhomeruntray/issues/34)__)
* Upgrade to Visual Studio 2022 (__[Issue 21](https://github.com/djp952/hdhomeruntray/issues/21)__)
* Add 'Unpin Automatically' setting (__[Issue 31](https://github.com/djp952/hdhomeruntray/issues/31)__)
   
**[Build 8029 - v0.9.2 (2021.12.25)](https://github.com/djp952/hdhomeruntray/releases/tag/0.9.2)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/33)   
* Public Beta 2
* Implement Windows x64 build and packaging (__[Issue 9](https://github.com/djp952/hdhomeruntray/issues/9)__)
* Fix problem with application not closing with install/uninstall (__[Issue 30](https://github.com/djp952/hdhomeruntray/issues/30)__)
   
**[Build 8025 - v0.9.1 (2021.12.21)](https://github.com/djp952/hdhomeruntray/releases/tag/0.9.1)**   
[Release Notes](https://github.com/djp952/hdhomeruntray/discussions/29)   
* Initial Public Beta   
* Change the IP address label in the device details form to a hyperlink that opens the device web page
* Dynamically generate the tray icon GUID based on a hash of the executable path (__[Issue 15](https://github.com/djp952/hdhomeruntray/issues/15)__)
