# Secure Reliable Transport protocol

The SRT Protocol is originally developed by [Haivision](https://www.haivision.com/products/srt-secure-reliable-transport/) and is now supported by an increasing range of [industrial partners](https://www.srtalliance.org). 

> SRT is an open source video transport protocol and technology stack that optimizes video streaming performance across unpredictable networks. With secure streams and simplified firewall traversal, SRT delivers the best quality video over the worst networks.​

The SRT Protocol is open source (on [GitHub](https://github.com/Haivision/srt)), and integrated in [GStreamer Bad Plugins](https://gstreamer.freedesktop.org/documentation/srt/index.html?gi-language=c). 

There are open and free ressources to send or receive SRT streams;
* [Softvelum](https://softvelum.com/srt/)
* [Haivision](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/)


# SRT in vimix

With vimix, you can both broadcast the output to the network, or receive an SRT stream in a source.

![SRT vimix](https://brunoherbelin.github.io/vimix/images/manual_srt_broadcast.png)

## SRT Broadcast vimix Output 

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

# SRT Broadcaster from a phone or a tablet

Some free apps allow streamer from a phone or a tablet. 

## [Larix Broadcaster](https://softvelum.com/larix/) by Softvelum

After installing [Larix Broadcaster](https://softvelum.com/larix/), setup a stream to broadcast the camera video stream:
 * URL starts with `srt://`
 * URL then sets the IP : for broadcasting to anyone, use IP `0.0.0.0`.
 * URL then has a column followed by a Port number, e.g., `:7071`
 * Use SRT Sender mode `Listener` to wait for calls from vimix

![manual_srt_laryx_broadcast_config](https://brunoherbelin.github.io/vimix/images/manual_srt_laryx_broadcast_config.png)

Exit configuration and in main app window press the Record button. The active setting for streaming is indicated in lower-left corner.

![manual_srt_laryx_broadcast](https://brunoherbelin.github.io/vimix/images/manual_srt_laryx_broadcast.png)

On vimix side, create an SRT receiver source with the IP of the device (e.g., here my phone has IP `192.168.0.19` in my home network) and the Port selected in Laryx app (e.g., `:7071`, see above).


## [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/) by Haivision

Setting-up streaming with [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/) requires the following steps:
1. `Configure your Services` (from the main menu)
1. `Add Services`
1. `Setup a local lineup channel list` (choose a name and a logo)
1. `Add a Channel`: with function [STREAM], Protocol [SRT], Mode [Listener] and Port (e.g., you can leave default 5000, or put 7071 as above).

To then launch streaming, you should:
1. `Go to the Browser` (from the main menu)
1. clic on the channel you created
1. hit Play > [PREVIEW mode switches to STREAMING]

![manual_srt_haivision_source](https://brunoherbelin.github.io/vimix/images/manual_srt_haivision_source.jpg)

