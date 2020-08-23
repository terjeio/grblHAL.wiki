### Compiling GrblHAL

__NOTE:_= this information is only partly relevant for the master branch. Setting compile time options via the IDE or compiler command line is currently only available for the test branch.

#### Compile time configuration

The configuration scheme has been updated to make it simpler and to allow the use of makefiles/compiler symbol definitions to select options.

Files involved are:

* _my_machine.h_ - for driver specific options such as which board to compile for and for enabling driver features. Note that a few drivers do have this file available.
* _grbl/config.h_ - for options common to all drivers.

These two are normally the files most end users need to modify, at least _my_machine.h_ should be checked and possibly be changed for the board map to use.

* _*\_map.h_ - for board pin assignments etc. 

These files should normally not be changed by end users, it is recommended to to create a new one instead should the need arise.

* _driver.h_ - used for driver specific options, handles the selected options in _my_machine.h_ or from compiler command line options.
* _grbl/grbl.h_ - used for basic settings. Changing settings in this file may break senders.
* _grbl/defaults.h_ - for default values for the `$<n>` settable options. Do not change these unless adding new settings. Override in _grbl/config.h_ instead or use `$<n>` commands at run time to set values.

These files should normally not be changed by end users.

#### Arduino IDE

To be completed.

#### Eclipse based IDE

The STM32F4xx driver is used in the example below, substitute this with your choice of driver. Note that there may be slight differences between the different IDEs in how this is done.

* Download the grblHAL code \(and unpack if as a .zip file\) to somewhere outside the project workspace.
* Copy the content of the root _grbl_ folder to _drivers/STM32F4xx/grbl_.
* Copy the content of any plugin folders to the corresponding driver plugin folder.  
There is no need for this if plugins are not needed. 
* In the STM32CubeIDE select _File > Import > General > Existing projects into workspace_.
* Select your drivers/STM32F4xx folder for _Select root directory_.
* Check _Copy projects into workspace_ if you want it added to your current workspace. It is recommended that you do so.
* Click _Finish_.
* Right click the project and select _Build project_ to build.

How to flash will vary for the different IDEs and also for what kind of board. Some will require an external debug probe, some has an on board debug probe and some even allow copying the binary file to a flash drive that the board may present.

Compile time configuration can be done from the IDE by adding symbols via the UI. An example for the STM32CubeIDE:

We want to use the CNC3040 board map for a four axis machine with native serial over USB communication.  
To set this up right click on the project root in _Project Explorer_ and select _Properties > C/C++ General > Paths and Symbols > Symbols_.

Add `OVERRIDE_MY_MACHINE`, this will disable any options selected in _my_machine.h_.  
Add `BOARD_CNC3040`, this to select the board pin mappings file.  
Add `N_AXIS` and set the value to `4`.  
Add `USB_ENABLE` and set the value to `1`.  

_Apply and Close_ and then rebuild - there is no need to change source files if this option is used. :-)

__Note:__ All options in _grbl/config.h_ can also be set like this.  
__Note:__ Do _not_ change or delete existing symbols unless told so in the driver ReadMe.


![STM32 Symbols](images/STM32_Symbols.png)

---
2020-08-23