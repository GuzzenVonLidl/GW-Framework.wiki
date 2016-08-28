This framework is made as a mission making tool for Guerrillas of Liberation with the intent to make anyone capable of creating but also mission making as easy as possible.

### [Getting Started] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)
* [Before you start editing] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started#Recommended-Tools)
* [Copy Files] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started#file-setup)
* [Placing your Units] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)
* [Changing Settings] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)

### [For Developers] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)
* [About Macros] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)
* [Creating your own module] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)
* [Debugging] (https://github.com/GuzzenVonLidl/GW-Framework/wiki/Getting-Started)

## CBA Required
This framework requires CBA A3 and all of this components.  
Main reason for this is instead of having infinite loops that runs all the time, CBA have created awesome eventhandlers for all sort of events for performance, same thing goes for macros

## Code Editor
I highly recommend using a code editor like Notepad++.  
It will help you spot errors in your code by using syntax highlighting.  
You can download a plugin for Notepad++ that is specifically made for Arma 3 code but, setting Notepad++ language to C++ should be sufficient.

http://notepad-plus-plus.org/download/

## Important Note
The Arma coding is riddled with bad & buggy code but we will try to make update it as soon as we know about it.
If you see a error please make a post in the **issue tracker** and we will get right on it.
# Framework

### Features

* **CBA Integration** - Built with CBA eventhandlers and macros for maximum performance
* **All Platforms** - Supports Local hosted & dedicated server
* **Fully Modular** - Meaning that everything is easily configurable
* **Modular Framework** - Systems that are bundled together for easy configurable settings and is build for high performance
* **Debugging system** - Full logging with possibility to output just to admins
* **Large Library** - Large Library of Functions

### Basic Modules
(For full list go to modules folder)
* **Environment** - Sets environment parameters from mission lobby, with advanced weather effects such as deadly lightning
* **Gear** - Extremely fast and Easy to use gear system for Units and Vehicles.  
AI units will automaticity be assigned gear according to their role and side.
* **HeadlessController** - Automaticity transfers units spawned through either editor, scripts or zeus, With the possibility to black-list units
* **Performance** - Clean up script, removes vehicles units and items that's been dropped, however only if players is far enough from it
* **Radio** - Auto detect if ACRE2 or TFAR is used and equips radios
* **Startup** - Displays starting location, time & date. Also blocks any damage done within the first few minutes
