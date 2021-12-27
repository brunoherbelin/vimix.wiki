# __vimix__ TouchOSC Mk1 Layout

[TouchOSC Mk1](https://github.com/brunoherbelin/vimix/wiki/TouchOSC-companion#getting-osctouch-mk1) is a powerful and configurable OSC client by <https://hexler.net> that can send and receive OSC messages from a tablet or a smartphone (Android or IOS). A [dedicated layout](https://github.com/brunoherbelin/vimix/wiki/TouchOSC-companion#setup-the-vimix-osctouch-layout) is available to dialogues in real-time with a __vimix__ program running on your computer.

The `Mixing` panel allows controlling the output and the alpha of up to 9 sources.   

![TouchOSC mixing vimix](https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20mixing.jpg)

The `Current source` panel allows controlling the vimix source currently selected.

![TouchOSC mixing vimix](https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20current.jpg)

Tip: to synchronize TouchOSC with vimix (e.g. after loading a session), tap on the `sync` orange button in the lower-left corner.

# Getting TouchOSC Mk1

Go to <https://hexler.net/touchosc-mk1> and follow the [instructions to get TouchOSC Mk1](https://hexler.net/touchosc-mk1#get).

/!\  Yes, the [Mk1 version of TouchOSC](https://hexler.net/products) is older, but the app is free...

# Setup the __vimix__ TouchOSC Layout

On your remote device (tablet or phone), go to the github repository of __vimix__ and navigate to the `vimix/rsc/osc/` directory and select the file `vimix.mk1.touchosc`. Download the file.

<https://github.com/brunoherbelin/vimix/blob/master/rsc/osc/vimix.mk1.touchosc>

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%200.png" width="300">

Launch TouchOSC Mk1 on your remote device. On first launch it is not configured. Select a `Layout`.

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%201.png" width="300">

Choose to `Add from File` and navigate to the _folder_ containing your downloaded file.

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%202.png" width="300">
<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%203.png" width="300">

Choose vimix.mk1.touchosc and validate in the list of layouts.

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%204.png" width="300">
<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%205.png" width="300">

Now configure the `OSC` protocol: enter the IP of the Host machine (computer running __vimix__) and set the Ports. Defaults ports are 7000 (for sending to vimix) and 7001 (for receiving from vimix). You can change them in the Settings panel of __vimix__.

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%206.png" width="300">
<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%207.png" width="300">

All good ! `Done` with the setup, ready to play with TouchOSC & __vimix__.

<img src="https://github.com/brunoherbelin/vimix/blob/c103b7d88392264c85f9ffe3ecf30fe15d3d435f/docs/images/TouchOSC%20Mk1%20vimix%20tuto%208.png" width="300">

