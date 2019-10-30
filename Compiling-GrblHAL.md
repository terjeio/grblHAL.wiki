After downloading and deciding which processor to compile for some file copying has to be done. Start with the driver folder, move or copy it to the folder of your choice (or leave it in place?).

Since the core grbl code is common for all drivers, and I did not want to include it in all, it has to be copied to the target driver folder. Perhaps someone with good knowledge of Git can provide some input to how to better organise this project? For my private subversion repository I use externals...

Copy the content of the GRBL root folder to the driver GRBL folder. If your compilation environment is set up correctly (more on this later) you should be now able to compile...

For most of the drivers I use the Eclipse IDE to compile and upload. SAMD21 and SAM3X8E is compiled using the Arduino IDE and the ESP32 driver is compiled using the ESP IDF.

Be aware that many drivers has a range of configuration options, please refer to the relevant drivers driver.h file. I have tried to standardise these options across drivers.

I know that this page needs a lot of additional work, input will be appreciated.