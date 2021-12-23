# vimix Open Sound Control API

## OSC messages format

All OSC messages addresses (in and out) are in the form:

`/vimix/[target]/[attibute]  {arguments}`

Where 
* `/vimix` prefix is always present
* `target` is the object targeted by the message
* `attribute` is the parameter of the target that is affected by the message

Depending on the `attribute`, the OSC message can be associated with a list of arguments.   
Arguments for vimix messages are of *always* of type `float`. 

## `output` target

`/vimix/output/enable` : Enables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to enable or disable the output.    
> Example; `/vimix/output/enable f 0.0` disables the output.

`/vimix/output/disable` : Disables the output window

> _Optional argument_ : if a value is passed, it is considered as `true` (>0.5) or `false` (<0.5) to disable or enable the output.    
> Example; `/vimix/output/disable f 0.0` enables the output.

`/vimix/output/fading f {alpha}` : Fades the rendering output

> _Mandatory argument_ : the value is used to fade the rendering output between visible (1.0) or black (0.0).    
> Example; `/vimix/output/fade f 0.5` is 50% faded output.

