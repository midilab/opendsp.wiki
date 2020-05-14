
# MIDI User Interface Mapping

You can and should control OpenDSP via MIDI or [OSC](OSCMap)- to use it as a standalone audio/video gear with no need for monitors, keyboards or mouse.  
  
- Control OpenDSP General
- Load Modules
- Load Projects
- Control Modules Parameters

# Maps

**OpenDSP**: Channel 16
  
Load MOD:    
Load by value: CC 79    
Load by select knob: CC 85(select mod knob), CC 86(change mod button)  
  
Load MOD Project:  
Load by Program Change: Just send a program change  
Load by value: CC 87  
Load by select knob: CC 89(select mod project knob), CC 90(change mod project button)  
  
OpenDSP Manage:  
Restart: CC 83  
Force Display: CC 80 (0-41: off, 42-84: native, 85-127: virtual)  
  
**Modules** Channels from 1 to 15
