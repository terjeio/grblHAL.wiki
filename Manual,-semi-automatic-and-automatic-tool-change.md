### Manual, semi-automatic and automatic tool change
---

The grblHAL has core support for tool change functionality via `M6`. Manual or semi-automatic tool change options are available when the driver and the sender supports the tool change protocol extension. Automatic tool change (ATC) mode requires driver support and is fully transparent to the sender.

#### Tool change modes:

* __Normal or basic mode \(0\)__  
This mode is present in all versions of grblHAL and is 100% manual. Commands for stopping spindle and coolant and possibly moving to a tool change position should be added to the gcode program, as well as restoring spindle, coolant and position after the tool change is complete.

* __Manual touch off \(1\)__  
Manual touch off mode will stop the spindle and coolant and then move the linear axis to the home position for the tool change. After the tool is changed a manual or automatic touch off by the `$TPW` command has to be performed before a cycle start is issued. On receiving the cycle start command the spindle and coolant is restored and the controlled point \(tool tip\) is moved back to the original position. If manual touch off is performed typically the new offset position is entered in the sender DRO before issuing the cycle start command. If automatic touch off succeeds the cycle start command is issued automatically.

* __Manual touch off @ G59.3 \(2\)__  
This mode is similar to mode 1 above, the difference is a move to the G59.3 offsets is added after the move to the home position. This is useful when a predefined position is used for the tool touch off.

* __Automatic touch off @ G59.3 \(3\)__  
Again similar to mode 1 above, the difference is when the cycle start command is issued an automatic tool touch off is performed on the tool sensor at the G59.3 offsets.

* __Ignore \(4\)__  
Record the tool number and ignore `M6`.

* __Automatic tool change \(ATC\)__  
This mode is fully transparent to the sender and is driver/plugin specific. Currently there are no publicly available implementations, however I am experimenting with a low cost version for my mini mill that I might publish later as a separate project.

__Note:__ Mode 1 - 3 is available from build 20200805, mode 4 from build 20200929. [Setting](Additional-or-extended-settings.md#Manual-tool-change-settings) `$341` is used to set the mode and settings `$342` - `$344` for probing distance and feed rates. 

__Note:__ Automatic touch off mode and the `$TPW` command requires an initial tool length offset to be established before use. This can be done by manually issuing a tool change command for the first tool and then setting the offset by issuing a `$TLR` system command.

#### System commands:

`$TLR` command is a shorthand for `T`ool `L`ength `R`eference. Used to set the initial tool length reference.

`$TPW` command is a shorthand for `T`ool `P`robe `W`orkpiece. This command is only available in mode 1 and 2 and is used to start a probing sequence in order to change the dynamic tool offset for the new tool. It requires a tool length sensor of some form, typically on the workpiece itself.

#### Protocol extension:

When a `M6` command is executed by grblHAL it will change its state to `Tool` and suspend processing of subsequent commands. It will then wait for a tool change acknowledge from the sender \(real time command `0xA3`\). When the sender sends the acknowledge it has to suspend sending new commands from any running gcode program, enable jogging and allow setting the linear axis offset after touch off.

When the tool change acknowledge is received by grblHAL it will make a copy of the current input stream buffer, flush it and accept new commands. Motion commands except jogging is not allowed and will return error 40 as long as the tool change is pending. When the tool change is completed a cycle start command is issued by the sender \(or via the cycle start control signal\) upon which the saved buffer will be reinstated and normal processing restored.

---
2020-09-29
