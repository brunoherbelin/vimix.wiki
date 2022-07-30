# Secure Reliable Transport protocol

The SRT Protocol is originally developed by [Haivision](https://www.haivision.com/products/srt-secure-reliable-transport/) and is now supported by an increasing range of [industrial partners](https://www.srtalliance.org). 

> SRT is an open source video transport protocol and technology stack that optimizes video streaming performance across unpredictable networks. With secure streams and simplified firewall traversal, SRT delivers the best quality video over the worst networks.​

The SRT Protocol is open source (on [GitHub](https://github.com/Haivision/srt)), and integrated in [GStreamer Bad Plugins](https://gstreamer.freedesktop.org/documentation/srt/index.html?gi-language=c). 

# SRT in vimix

With vimix, you can both broadcast the output to the network, or receive an SRT stream in a source.

![SRT vimix](https://brunoherbelin.github.io/vimix/images/manual_srt_broadcast.png)

## SRT Broadcast Output 

To activate SRT Broadcast of vimix output, select the menu "Stream" and choose "Broadcast SRT" of the Output window;

![SRT Broadcast vimix](https://brunoherbelin.github.io/vimix/images/SRT%20broadcast%201.png)

You can set the network Port for SRT Broadcasting in the Settings panel.

![SRT Broadcast options](https://brunoherbelin.github.io/vimix/images/SRT%20broadcast%202.png)

## SRT Receiver Stream source

To receive an SRT stream in vimix, create a new source with '+' and select "Connected" and then  "SRT Broadcaster". 

![SRT Receive](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%201.png)

The connection parameters shall then be entered to connect to a network IP address with a given Port.
After pressing "Call", an SRT Receiver is established:

![SRT Receive source](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%202.png)

If the connection succeeded, Create the source to add it to vimix:

![SRT Receive source](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%203.png)



