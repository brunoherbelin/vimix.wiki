# Overview of vimix OSC messages format

The OSC messages that vimix accepts and sends are in the form:

`/vimix/[target]/[attibute]  {arguments}`

Where 
* the `/vimix` prefix is always present,
* `[target]` is the object targeted by the message. The sections below detail which target to use,
* `[attribute]` is the parameter of the target that is affected by the message, as detailed hereafter.

Depending on the `attribute`, the OSC message can be associated with a list of arguments.   
Arguments for vimix messages are **always** of type `float`. 

# The `output` target

The target `output` affects the global output window rendering.  
The possible attributes are:

#### `enable` : Enables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to enable or disable the output.    
> Example; `/vimix/output/enable` enables the output, `/vimix/output/enable f 0.0` disables the output.

#### `disable` : Disables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to disable or enable the output.    
> Example; `/vimix/output/disable` disables the output, `/vimix/output/disable f 0.0` enables the output.

#### `fading` : Fades the rendering output

> _Mandatory argument_ : the value is used to fade the rendering output between visible (1.0) or black (0.0).    
> Example; `/vimix/output/fade f 0.5` sets fading to 50%.


# The `current` target

The target `current` sets which source is active or changes the attribute of the currently active source.   

## Attributes to change active source

#### `next` : Set next source as current.   

> Example; `/vimix/current/next` is equivalent to pressing [TAB] in vimix

#### `previous` : Set previous source as current.   

> Example; `/vimix/current/previous` is equivalent to pressing [SHIFT]+[TAB] in vimix

#### A number N : Set source at index N as current.   

> _Optional argument_ : if a value is passed, it is used for the sending back the status of all sources.   
> Example; `/vimix/current/0` sets source at index 0 to be current, equivalent to clicking on source at index 0 (first in list) in the left source panel.

## Change attributes of the active source

The target `current` can also be used to identify the **source** to modify (see next section).


# Target a source by name, by index, or as `current`
 
To target a source by name, use the exact string of characters (case sensitive).    
To target a source by index, use its position (index) in the left source panel (starting at 0).   
NB: If the name or the index are not valid, the call is ignored (an error message is logged).

> Example : `/vimix/SrcName/alpha f 1.0` sets alpha of the source named 'SrcName' to 100% opacity     
> `/vimix/1/alpha f 1.0` sets alpha of the source at index 1 to 100% opacity     
> `/vimix/current/alpha f 1.0` sets alpha of the current source to 100% opacity     

## Attributes to control a source

When the target is able to identify a source by its name, by its index, or as the `current` active source, the following attributes are used to modify it.   

#### `play` : Set source to Play

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to play or pause the source.   
> Example; `/vimix/current/play` set the source to play, `/vimix/current/play f 0.0` set the source to pause.

#### `pause` : Set source to Pause

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to pause or play the source.   
> Example; `/vimix/current/pause` set the source to pause, `/vimix/current/pause f 0.0` set the source to play.

#### `replay` : Restart the source to its beginning
> Example; `/vimix/current/replay` 

#### `alpha` : Set the opacity of the source (inverse of transparency)

> _Mandatory argument_ : the value is used to set the source opacity between visible (1.0) and transparent (0.0).    
> Example; `/vimix/current/alpha f 0.5` sets opacity to 50%.

#### `tranparency` : Set the transparency of the source (inverse of alpha)

> _Mandatory argument_ : the value is used to set the source transparency between transparent (1.0) and visible (0.0).    
> Example; `/vimix/output/transparency f 0.5` sets opacity to 50%.


#### `depth` : Set the depth of the source (Layer view)

> _Mandatory argument_ : the value is used to set the source depth, its position in the Layers View between 0.0 (back) and 12.0 (front).
> Example; `/vimix/output/depth f 6.0` sets depth of the current source to 6.0 (middle of the workspace).

#### `grab` : Change the position of the source (Geometry view)

> _Mandatory arguments_ : two floats are used to indicate the speed (direction and amplitude) of movement to move the source in the Geometry View
> Example; `/vimix/output/grab f 1.0 1.0` grabs the source towards the upper right.

#### `resize` : Change the size of the source (Geometry view)

> _Mandatory arguments_ : two floats are used to indicate the speed (direction and amplitude) of scaling to change the size of the source in the Geometry View
> Example; `/vimix/output/resize f 1.0 1.0` enlarges the source width and height.
> `/vimix/output/resize f -1.0 -1.0` reduces the source width and height.


#### `turn` : Change the angle of the source (Geometry view)

> _Mandatory argument_ : one value is used to indicate the angular speed (direction and amplitude) of rotation to apply on the source in the Geometry View
> Example; `/vimix/output/turn f 1.0` turns the source in clockwise direction.


#### `reset` : Reset the position, scale and angle of the source (Geometry view)

> Example; `/vimix/output/reset` 


