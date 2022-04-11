# Secure Reliable Transport protocol

The SRT Protocol is originally developed by [Haivision](https://www.haivision.com/products/srt-secure-reliable-transport/) and is now supported by an increasing range of [industrial partners](https://www.srtalliance.org). 

> SRT is an open source video transport protocol and technology stack that optimizes video streaming performance across unpredictable networks. With secure streams and simplified firewall traversal, SRT delivers the best quality video over the worst networks.​

The SRT Protocol is open source (on [GitHub](https://github.com/Haivision/srt)), and integrated in [GStreamer Bad Plugins](https://gstreamer.freedesktop.org/documentation/srt/index.html?gi-language=c). 

# SRT in vimix

## Broadcast

To activate SRT Broadcast of vimix output, select the menu "Stream" and choose "Broadcast SRT" of the Output window;

![SRT Broadcast vimix](https://github.com/brunoherbelin/vimix/blob/0f4076acab4b447b16e52897f489627a28bf4184/docs/images/SRT%20broadcast%201.png)

You can set the network Port for SRT Broadcasting in the Settings panel.

![SRT Broadcast options](https://github.com/brunoherbelin/vimix/blob/0f4076acab4b447b16e52897f489627a28bf4184/docs/images/SRT%20broadcast%202.png)

## Stream source

To receive an SRT Broadcast in vimix, create a new source with '+' and select "Connected" and enable "SRT Broadcaster". 

The connection parameters shall then be entered to connect to a specific Port on a given network IP address:

![SRT Receive](https://github.com/brunoherbelin/vimix/blob/0f4076acab4b447b16e52897f489627a28bf4184/docs/images/SRT%20vimix%20receive%201.png)

After pressing "Call", an SRT Receiver source will be created:

![SRT Receive source](https://github.com/brunoherbelin/vimix/blob/0f4076acab4b447b16e52897f489627a28bf4184/docs/images/SRT%20vimix%20receive%202.png)

![SRT Receive source](https://github.com/brunoherbelin/vimix/blob/0f4076acab4b447b16e52897f489627a28bf4184/docs/images/SRT%20vimix%20receive%203.png)



