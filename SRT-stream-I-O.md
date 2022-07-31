# Secure Reliable Transport protocol

The SRT Protocol is originally developed by [Haivision](https://www.haivision.com/products/srt-secure-reliable-transport/) and is now supported by an increasing range of [industrial partners](https://www.srtalliance.org). 

> SRT is an open source video transport protocol and technology stack that optimizes video streaming performance across unpredictable networks. With secure streams and simplified firewall traversal, SRT delivers the best quality video over the worst networks.​

The SRT Protocol is open source (on [GitHub](https://github.com/Haivision/srt)), and integrated in [GStreamer Bad Plugins](https://gstreamer.freedesktop.org/documentation/srt/index.html?gi-language=c). 

There are several open / free resources to send and receive SRT streams. Here are the ones I tested:
* [Softvelum](https://softvelum.com/srt/)
* [Haivision](https://www.haivision.com/products/player-set-top-boxes/)

## Caller and Listener

[The Caller-Listener Handshake](https://github.com/Haivision/srt/blob/master/docs/features/handshake.md#the-caller-listener-handshake) defines how two processes agree to establish an SRT connection; the Caller is the Initiator of the connection, and the Listener is the Responder. Caller and Listener roles are independent of the direction of streaming, i.e. the sender of a video (streamer) could be Caller or Listener, depending on the established roles.

# SRT in **vimix**

With **vimix**, you can both broadcast the output to the network, or receive an SRT stream in a source. This allows sending the output of **vimix** to another computer the receiving SRT stream as a source in **vimix**:

![SRT vimix](https://brunoherbelin.github.io/vimix/images/manual_srt_broadcast.png)

The way **vimix** implements the Caller-Listener roles is the following
* The Output SRT broadcast is a Listener; this way, streaming is pending until a Caller establishes the connection. Only the caller has to know the IP and Port of vimix.
* The SRT Receiver source is a Caller; this way, the streaming is active only when the calling a SRT listener is successful. 


## SRT Broadcast vimix Output 

To activate SRT Broadcast of **vimix** output, select the menu `Stream` of the Output window and choose `Broadcast SRT`;

![SRT Broadcast vimix](https://brunoherbelin.github.io/vimix/images/SRT%20broadcast%201.png)

You can configure the network `Port` for SRT Broadcasting in the `Settings` panel.

![SRT Broadcast options](https://brunoherbelin.github.io/vimix/images/SRT%20broadcast%202.png)

## SRT Receiver Stream source

To receive an SRT stream in **vimix**, create a new source with `+` and select `Connected` and then  `SRT Broadcaster`. 

![SRT Receive](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%201.png)

The connection parameters shall then be entered to connect to a network IP address with a given Port. 
After pressing `Call`, an SRT Receiver is established:

![SRT Receive source](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%202.png)

If the connection succeeded, `Create` the source to add it to **vimix**:

![SRT Receive source](https://brunoherbelin.github.io/vimix/images/SRT%20vimix%20receive%203.png)

# SRT Broadcast from a phone or a tablet

Here are some solutions for streaming the camera image from a phone or a tablet (Android or iOS). 

## [Larix Broadcaster](https://softvelum.com/larix/) by Softvelum

After installing [Larix Broadcaster](https://softvelum.com/larix/), setup a `Connection` to broadcast the camera video stream:
 * Enter a name (e.g., "vimix")
 * Enter the URL 
    *  start with `srt://`
    *  sets the IP : for accepting calls from anyone, use IP `0.0.0.0`.
    *  enter a column `:` followed by a Port number, e.g., `:7071`
 * Select SRT Sender mode `Listener` to wait for calls from **vimix**

> TIP: the app lists for you the valid IP addresses for calling this connection (here, it shows the IP address of the device in local network is "192.168.0.19").

![manual_srt_laryx_broadcast_config](https://brunoherbelin.github.io/vimix/images/manual_srt_laryx_broadcast_config.png)

Save the configuration and return to the main app window. The connection settings are stored and can be activated / deactivated; the active connection for streaming is indicated in lower-left corner.

Press the Record button (red circle) to start the streaming (i.e., listen to incoming calls).

![manual_srt_laryx_broadcast](https://brunoherbelin.github.io/vimix/images/manual_srt_laryx_broadcast.png)

On vimix side, create an SRT receiver source with the IP of the device (e.g., here IP is "192.168.0.19" in local network) and the Port selected in Laryx app (e.g., `7071`, see above).

![manual_srt_laryx_receive](https://brunoherbelin.github.io/vimix/images/manual_srt_laryx_receive.png)

## [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/) by Haivision

Setting-up streaming with [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/) requires the following steps:
1. `Configure your Services` (from the main menu)
1. `Add Services`
1. `Setup a local lineup channel list` (choose a name and a logo)
1. `Add a Channel`: with function [STREAM], Protocol [SRT], Mode [Listener] and Port (e.g., `7071`).

To then launch streaming, do the following:
1. `Go to the Browser` (from the main menu)
1. Select the channel you created
1. hit Play > : [PREVIEW] mode switches to [STREAMING]

![manual_srt_haivision_source](https://brunoherbelin.github.io/vimix/images/manual_srt_haivision_source.jpg)

# SRT Player on a phone or a tablet

Here are some solutions for receiving the output of **vimix** on a phone or a tablet (Android or iOS). 

