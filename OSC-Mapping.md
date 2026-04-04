# Open Stage Control and Midi Device to Control Vimix

[Open Stage Control](https://openstagecontrol.ammd.net/) is a Libre and modular OSC / MIDI controller.
[ThomZenTury](https://github.com/ThomZenTury) developed a dedicated user interface in Open Stage Control for vimix.

Check it out on github [https://github.com/ThomZenTury/OSC-Vimix-UI](https://github.com/ThomZenTury/OSC-Vimix-UI) and follow the tutorial videos:



[![image](https://github.com/user-attachments/assets/e8e7c71d-8a78-460e-bd82-3f56e105a127)](https://youtu.be/c5HhdBt-ceY)


* part 1: https://youtu.be/c5HhdBt-ceY
* part 2: https://youtu.be/fKlg2WOcLbc
* part 3: https://youtu.be/zb7PvSJN7cE
* part 4: https://youtu.be/gGfWpuypMzU



Other tutorial: Mapping OSC with MIDI:

[![Vimix VJing Tutorial - 10](https://github.com/user-attachments/assets/664a53ab-e1b8-44ea-b768-211391b71847)](https://youtu.be/vkHV9qQY07A)


# MIDI to OSC mapping with Chataigne

[Chataigne](https://benjamin.kuperberg.fr/chataigne) is a powerful software for controlling and synchronizing events for shows, interactive installations or prototyping. It can for example create mapping between MIDI and OSC messages for vimix.

Thanks to [Lupin3rd](https://github.com/lupin3rd) for developing a [vimix module](https://github.com/lupin3rd/vimix-chataigne-module) for Chataigne. See demo:

[![image](https://github.com/brunoherbelin/vimix/assets/60393189/7557b739-b15b-48b7-aa48-970ae14e6943)](https://www.youtube.com/watch?v=gfelSTZ6fpg)



# MIDI to OSC mapping with MidiMonster

![midimonster-vimix](https://github.com/pilarmera/midimonster-vimix/raw/main/midimonster-vimix-01.png)

[Midimonster](https://midimonster.net/) is an universal control and translation tool for most show control protocols, allowing to map several inputs to OSC messages for vimix.

Thanks to [Pilar](https://github.com/pilarmera) for sharing the [Github repository for midimonster-vimix](https://github.com/pilarmera/midimonster-vimix) to interface with the Korg nanoKONTROL2 controller.

Thanks to [RKelln](https://github.com/RKelln) for sharing the example below of a Midimonster configuration file working with an APC40 MKII (see [issue #62](https://github.com/brunoherbelin/vimix/issues/62)):

```
; MIDI to OSC for vimix

[backend midi]
name = MIDIMonster
detect = on

[backend osc]
;detect = on

[osc vimix]
bind = * 7001
dest = 127.0.0.1 7000
root = /vimix

; Pre-declare the values so the range mapping is correct
/*/play = f 0.0 1.0
/*/pause = f 0.0 1.0
/*/alpha = f 0.0 1.0
/*/tranparency = f 0.0 1.0
/*/loom = f 0.0 1.0
/*/position = ff 0.0 1.0 0.0 1.0
/*/grab = ff 0.0 1.0 0.0 1.0
/*/size = ff 0.0 1.0 0.0 1.0
/*/resize = ff 0.0 1.0 0.0 1.0
/*/angle = f 0.0 1.0
/*/depth = f 0.0 12.0
/*/lock = f 0.0 1.0
/*/brightness = f -1.0 1.0
/*/contrast = f -1.0 1.0
/*/saturation = f -1.0 1.0
/*/hue = f 0.0 1.0
/*/threshold = f 0.0 1.0
/output/fading = f 1.0 0.0
/output/enable = f 0.0 1.0
/output/disable = f 0.0 1.0
/output/fade* = f 0.0 1.0

[midi APC40]
read = APC40 mkII
write = APC40 mkII

[map]

; bottom faders to source alpha
APC40.ch{0..7}.cc7 > vimix./{0..7}/alpha

; master fader => output fading
APC40.ch0.cc14 > vimix./output/fading

; top knobs
; APC40.ch0.cc{48..55} > 

; device control knobs (right side)
; APC40.ch0.cc{16..23} > 
```


