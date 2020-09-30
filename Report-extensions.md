#### Realtime report:

`Status[:Substatus]|<WPos:|MPos:><axis positions>[|Bf:<block buffers free>,<RX characters free>][|PN:<signals>][|WCO:<axis offsets>][|WCS:G<coordinate system>][|Ov:<overrides>][|A:<coolant and spindle status letters>[|MPG:<0|1>][|H:<0|1>[,<axis bitmask>]][|D:<0|1\>][|Sc:<axisletters>][|TLR:<0|1>]`

New status, `Tool`, for manual tool change, driver dependent.
If supported the `NEWOPT:` report contains `TC` \(see below\) and a `M6` triggers the new state, if not `M6` returns error as before.
After the sender application receives a `Tool` state report it should suspend sending further blocks and acknowledge by sending `0xA3 (CMD_TOOL_ACK)`. grblHAL will then switch to a secondary input buffer allowing jogging commands etc, this until a cycle start is issued. Upon receiving the cycle start command grblHAL will revert to the primary input buffer and resume normal processing.  
__NOTE:__ currently state is not saved/restored so spindle stop/start etc. needs to be added to the gcode. No motion commands except jogging is allowed in `Tool` state.

Optional substatuses can be added to some statuses depending on `$10` setting flags.

`Run[:<1|2>]` - feed hold pending or probing.  
`1` - feed hold pending. A feed hold issued during a spindle synchronized motion will be delayed until this is finished. Until then this substate will be added.  
`2` - is probing motion.

`Alarm[:<alarm code>]` - current alarm code.

New status message `|WCS:G<coordinate system>` added on a coordinate system change.

New status message `|MPG:<0|1>` used to inform that a pendant has released/taken control of the input stream.  
`0` - pendant has released control, senders should resume normal operation - pendant enters listening mode.  
`1` - pendant has taken over input stream, senders should disable UI but still update controls.

New status message `|SD:<pct complete>[,<filename>]` used to inform status when streaming from SD card.

New status message `|H:<0|1>[,<axis bitmask>]` used to report homing status changes.  
`0` - homing is not complete.  
`1` - homing complete.  
`<axis bitmask>` is only added if single axis homing commands are enabled, if so this contains which axes are currently homed.

This status is only reported when homing is enabled and then on homing status changes.

New status message `|D:<0|1>` used to report radius/diameter mode changes.  
`0` - G8: radius mode \(default\).  
`1` - G7: diameter mode.

This status is only reported when lathe mode is enabled.

New status message `|Sc:<axisletters>` used to report which axes are scaled, only added on changes.  

New status message `|TLR:<0|1>` used to report tool length reference offset status, only added on changes.  
`0` - Not set.  
`1` - Set.

__NOTE__: Drivers and/or plugins may extend this report with additional elements. Senders should be able to handle that, as a minimum by ignoring them.

#### `$I` info report extensions:

Number of supported axes added to first line:  
`[OPT:<options>,<block buffer size>,<RX buffer size>,<number of axes>]`

A second line of options is added:  
[`NEWOPT:<comma separated list>]`

`<comma separated list>` can contain any of the following values:
```
SD - SD Card streaming available.
BT - Bluetooth streaming available.
WIFI - Wi-Fi streaming available.
ETH - Ethernet streaming available.
TC - Manual tool change (M6) available.
ATC - Automatic tool change (M6) available.
LATHE - Lathe mode configured.
SS - Spindle sync available.
PID - PID log data available.
```

Optional driver info, e.g:
```
[DRIVER VERSION:200928]
[DRIVER OPTIONS:USB]
[BOARD:CNC BoosterPack]
```

Optional plugin info, e.g.:
```
[PLUGIN:KEYPAD v1.00]
```
etc. for each plugin deciding to report itself.

#### `$G` - parser state report extensions:

Some missing from legacy grbl and new gcodes added:

`G7 G8 G43 G49 G50 G51 G73 G81 G82 G83 G85 G86 G89 G96 G97 G98 G99 M1 M50 M51 M53 M56 M60`

A new setting flag has been added to `$10` for pushing this report on changes \(following a status report request\).

#### `$#` - NGC parameters report extensions:

If scaling is active scaling factors are added:  
`[G51:<axis scaling factors>]`

If homing is enabled axis home positions in machine coordinates are added together with a bitmask indicating which axis values are valid.

`[HOME:<axis home positions>:<axis bitmask>]`

If a tool table is available \(a compile time option in _grbl/config.h_\) tool table contents is added.

`[T:<tool number>,<axis offsets>]`

`TLO` report may include offsets for all axes, dependent on compatibility level.

If tool length reference offset is set with the `$TLR` command, offset for the linear axis is added .  
__NOTE:__ This may change in future versions to include offsets for all axes. Senders aiming to use this report should be coded to handle that.

`[TLR:<tool length reference offset>]`

---
2020-09-30