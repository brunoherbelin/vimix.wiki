# Overview of vimix OSC messages format

All OSC messages that vimix accepts (in and out) are in the form:

`/vimix/[target]/[attibute]  {arguments}`

Where 
* the `/vimix` prefix is always present,
* `target` is the object targeted by the message. The sections below detail which target to use,
* `attribute` is the parameter of the target that is affected by the message, as detailed hereafter.

Depending on the `attribute`, the OSC message can be associated with a list of arguments.   
Arguments for vimix messages are **always** of type `float`. 

# The `output` target

The target `output` affects the global output window rendering.

`/vimix/output/enable` : Enables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to enable or disable the output.    
> Example; `/vimix/output/enable` enables the output, `/vimix/output/enable f 0.0` disables the output.

`/vimix/output/disable` : Disables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to disable or enable the output.    
> Example; `/vimix/output/disable` disables the output, `/vimix/output/disable f 0.0` enables the output.

`/vimix/output/fading f {alpha}` : Fades the rendering output

> _Mandatory argument_ : the value is used to fade the rendering output between visible (1.0) or black (0.0).    
> Example; `/vimix/output/fade f 0.5` sets fading to 50%.

# The `current` target

The target `current` sets which source is active or changes the attribute of the currently active source.   

## Set the active source

`/vimix/current/next` : Set next source as current.   
_(equivalent to pressing [TAB] in vimix)_

`/vimix/current/previous` : Set previous source as current.   
_(equivalent to pressing [SHIFT]+[TAB] in vimix)_

`/vimix/current/[N]` : Set source at index N as current.   
_(equivalent to selecting the source at index N in the left source panel)_

> _Optional argument_ : if a value is passed, it is used for the sending back the status of all sources.

## Change attributes of the active source

The `current` target can be used in place of the name or index to identify the **source target** (next section)

# Target a source by name, by index, or as `current`

When the target is able to identify a source by its name, by its index, or as the `current` active source, the following attributes are used to modify it.    
To target a source by name, use the exact string of characters (case sensitive).    
To target a source by index, use its position (index) in the left source panel (starting at 0). 

> Example : `/vimix/SourceName`, `/vimix/1`, `/vimix/current`

If the name or the index are not valid, the call is ignored (see error message in logs).

`/vimix/current/play` : Set source to Play

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to play or pause the source.   
> Example; `/vimix/current/play` set the source to play, `/vimix/current/play f 0.0` set the source to pause.

`/vimix/current/pause` : Set source to Pause

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to pause or play the source.   
> Example; `/vimix/current/pause` set the source to pause, `/vimix/current/pause f 0.0` set the source to play.

`/vimix/current/replay` : Restart the source to its beginning
> Example; `/vimix/current/replay` 

`/vimix/current/alpha f {alpha}` : Set the opacity of the source

> _Mandatory argument_ : the value is used set the source opacity between visible (1.0) and transparent (0.0).    
> Example; `/vimix/output/alpha f 0.5` sets opacity to 50%.

`/vimix/current/tranparency f {alpha}` : Set the transparency of the source

> _Mandatory argument_ : the value is used set the source transparency between transparent (1.0) and visible (0.0).    
> Example; `/vimix/output/transparency f 0.5` sets opacity to 50%.





