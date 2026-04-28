# Secure Reliable Transport protocol

The SRT Protocol was originally developed by [Haivision](https://www.haivision.com/products/srt-secure-reliable-transport/) and is now supported by an increasing range of [industrial partners](https://www.srtalliance.org). 

> SRT is an open source video transport protocol and technology stack that optimizes video streaming performance across unpredictable networks. With secure streams and simplified firewall traversal, SRT delivers the best quality video over the worst networks.​

The SRT Protocol is open source (on [GitHub](https://github.com/Haivision/srt)), and integrated in [GStreamer Bad Plugins](https://gstreamer.freedesktop.org/documentation/srt/index.html?gi-language=c). 

There are several open / free resources to send and receive SRT streams. Here are the ones I tested:
* [Softvelum](https://softvelum.com/srt/); player, camera broadcaster, and screencaster (well [documented](https://softvelum.com/larix/docs/)).
* [Haivision](https://www.haivision.com/products/player-set-top-boxes/); Haivision PlayPro allows both streaming and playing in a single app.

The [SRT Cookbook](https://srtlab.github.io/srt-cookbook/index.html) gives more info.

## Caller and Listener

[The Caller-Listener Handshake](https://github.com/Haivision/srt/blob/master/docs/features/handshake.md#the-caller-listener-handshake) defines how two processes agree to establish an SRT connection; the Caller is the Initiator of the connection, and the Listener is the Responder. Caller and Listener roles are independent of the direction of streaming, i.e. the sender of a video (streamer) could be Caller or Listener, depending on the established roles.

## Latency

SRT protocol ensures a reliable transfer of images thanks to a mechanisms of latency buffer on both sender and receiver sides; in short, with a latency of e.g., 1 second, the protocol has 1 second to send, receive, check, request again packets that are broken or incomplete, re-send, re-receive and re-check the correct reception of all packets before displaying the images. A long latency gives time to have perfect images.  For [live transmission](https://github.com/Haivision/srt/blob/master/docs/API/API.md#transmission-method-live), a minimal latency of 120ms is recommended.

# SRT in **vimix**

With **vimix**, you can both broadcast the output to the network and receive an SRT stream in a source. This allows sending the output of **vimix** to another computer that is receiving this SRT stream as a source in another instance of **vimix**:

![SRT vimix](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_broadcast.png)

The way **vimix** implements the Caller-Listener roles is the following:
* _The Output SRT broadcast is a Listener_; this way, streaming is pending until a Caller establishes the connection. 
* _The SRT Receiver source is a Caller_; this way, the streaming is active only when calling an SRT listener is successful. 

Only the callers have to know the IP of the machine streaming a video;
* a vimix SRT receiver source must know the IP of the device to call (e.g., another computer or a phone)
* a device with SRT player must know the IP of the machine running **vimix**

**vimix** sets the Latency to 200 ms on both sides.

## SRT Broadcast vimix Output 

To activate SRT Broadcast of **vimix**, select the menu `Stream` of the Display window and choose `SRT Broadcast`;

![SRT Broadcast vimix](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/SRT%20broadcast%201.png)

> TIP: mouse over the icon on the SRT Active Stream to show a tooltip with the full SRT URL of **vimix**; clic to copy URL to clipboard.

You can configure the network `Port` for SRT Broadcasting in the `Settings` panel;

![SRT Broadcast options](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/SRT%20broadcast%202.png)

## SRT Receiver Stream source

To receive an SRT stream in **vimix**, create a new source with `+`, select `Connected` source, and choose `SRT Broadcaster`. 

![SRT Receive](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/SRT%20vimix%20receive%201.png)

The connection parameters shall then be entered to connect to a network IP address with a given Port. 
After pressing `Call`, an SRT Receiver is established:

![SRT Receive source](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/SRT%20vimix%20receive%202.png)

If the connection succeeded, clic `Create` to add the source into **vimix**:

![SRT Receive source](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/SRT%20vimix%20receive%203.png)

If the connection did not succeed, a timeout message will be displayed (possible causes: the listener can be offline, the IP is wrong or the Port is incorrect).

# SRT with command line (gstreamer and ffmpeg)

## Receive an SRT Stream from **vimix** 

Given the `<ip>` of the machine running vimix (e.g. replace `<ip>` by 127.0.0.1 for testing on the same localhost), launch these commands to open a window receiving the SRT stream (see above to activate)

gstreamer;

    gst-launch-1.0 srtsrc uri=srt://<ip>:7070 ! decodebin ! videoconvert ! autovideosink

ffmpeg;

    ffplay -i "srt://<ip>:7070?mode=caller&latency=200"

## Send an SRT Stream to vimix

Examples sending test patterns to **vimix**

gstreamer;

    gst-launch-1.0 -v videotestsrc ! video/x-raw, height=360, width=640 ! videoconvert ! x264enc tune=zerolatency ! video/x-h264, profile=high ! mpegtsmux ! srtsink localport=7070 mode=listener 


ffmpeg;

    for i in {1..2}; do ffmpeg -f lavfi -re -i smptebars=duration=600:size=1280x720:rate=30 -c:v libx264 -f mpegts "srt://:7070?mode=listener&transtype=live"; done

_Note: the `for i in {1..2};`  is a hack to run the ffmpeg command twice in a row; vimix indeed first launches a query SRT stream to get the resolution and options, and secondly launches the creation of the source with the obtained parameters._

Play a video indefinitely (`stream_loop`)

    for i in {1..2}; do ffmpeg -stream_loop -1 -i ~/Videos/test.mp4 -an -c:v libx264 -f mpegts "srt://:7070?mode=listener&transtype=live"; done

# SRT in OBS studio

The [OBS documentation explains in details how to setup SRT](https://obsproject.com/wiki/Streaming-With-SRT-Or-RIST-Protocols). 
Here is a quick HOWTO for **vimix**.

## Receive vimix SRT stream in OBS

 - Activate 'SRT Broadcast' in **vimix**
 - Create a `Media Source` in **OBS** and uncheck 'Local File'. 
 - In the `Input` field, enter the SRT url in the form `srt://<ip>:<port>`, e.g. `srt://127.0.0.1:7070` 
 - `Input format` should automatically set to 'mpegts' (you can set to this value in case it doesn't).

## Send SRT stream from OBS

 - In `Settings` of **OBS**, set 'Stream' to `Custom` Service, and set Server to `srt://<ip>:<port>?mode=listener` (e.g. `srt://127.0.0.1:port?mode=listener`)
 - Activate `Start Streaming` in **OBS**
 - Create a `Connected` Source in **vimix**, with stream 'SRT Broadcaster'; set `<ip>` and `<port>` and press `Call` to create the source (see above).

# SRT Broadcast from a phone or a tablet

Here are some solutions for streaming from a phone or a tablet (Android or iOS). 

## [Larix Broadcaster](https://softvelum.com/larix/) by Softvelum

[Larix Broadcaster](https://softvelum.com/larix/) streams the image of the camera, like a remote webcam.

To setup a `Connection`, enter `Settings`, `Connection`, `New connection`:
 * Enter a name (e.g., "vimix")
 * Enter the URL 
    *  start with `srt://`
    *  sets the IP : for accepting calls from anyone, use IP `0.0.0.0`.
    *  enter a column `:` followed by a Port number, e.g., `:7071`
 * Set Mode to `Video only`
 * Select SRT Sender mode `Listener` 
 * You set a latency; use 200ms to match **vimix** broadcast latency.

> TIP: the app lists for you the valid IP addresses for calling this connection (here, it shows the IP address of the device in local network is "192.168.0.19").

![manual_srt_laryx_broadcast_config](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_broadcast_config.png)

Save the configuration and return to the main app window. The connection settings are stored and can be activated / deactivated; the active connection for streaming is indicated in lower-left corner.

Press the Record button (red circle) to start the streaming (i.e., listen to incoming calls).

![manual_srt_laryx_broadcast](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_broadcast.png)

On vimix side, create an SRT receiver source with the IP of the device (e.g., here IP is "192.168.0.19" in local network) and the Port selected in Laryx app (e.g., `7071`, see above).

![manual_srt_laryx_receive](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_receive.png)

## [Larix Screencaster](https://softvelum.com/larix/) by Softvelum

[Larix Screencaster](https://softvelum.com/larix/) streams the image displayed on screen (screen capture).

Setup of Screencaster is identical to the one of the Broadcaster above. 

![manual_srt_laryx_screencast_config](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_screencast_config.png)

The image on screen (here a phone under Android) can then be an SRT source in vimix. 
> Be careful; all what you do, including typing pin code, is displayed!

![manual_laryxscreencast_receive](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_laryxscreencast_receive.png)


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

![manual_srt_haivision_source](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_haivision_source.jpg)

# SRT Player on a phone or a tablet

Here are some solutions for receiving the output of **vimix** on a phone or a tablet (Android or iOS). 

To display the output of **vimix**, first make sure you have enabled SRT Broadcast vimix Output.

## [Larix Player](https://softvelum.com/player/) by Softvelum

[Larix Player](https://softvelum.com/player/) connects to an SRT stream and displays the video.

Add a stream with `+`, enter the URL starting with `srt://`, select `Caller` SRT Mode and SAVE.

> TIP: Choose "Don't set" to let SRT establish the latency in sync with **vimix** broadcast. Buffering can also be not too long (e.g., 500ms) for live streaming.

![manual_srt_laryx_player_config](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_player_config.png)

Open the stream you created; it will be displayed full screen on your device:

![manual_srt_laryx_player](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_laryx_player.png)

## [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/) by Haivision

To play an SRT stream with [Haivision Play Pro](https://www.haivision.com/products/player-set-top-boxes/haivision-play-pro/), follow these steps:
1. Select `Play an SRT Stream` from the main menu
1. Enter the SRT URL in the address, e.g., `str://192.168.0.20:7070`
1. Hit `Play`

![manual_srt_haivision_broadcast](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_srt_haivision_broadcast.jpg)
