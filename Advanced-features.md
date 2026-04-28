# Share vimix on local network (or in same machine)

When connected to a local network, all instances of **vimix** can communicate together, e.g., streaming their output to another **vimix** running on another computer.

![manual_newsource_3](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_newsource_3.png)

To allow streaming of the output to other **vimix**, enable `Share on local network` from the output window:

![Screenshot-stream-out](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/Screenshot-stream-out.png)

To receive the stream into another **vimix**, create a `Connected` source and select the name of the **vimix** stream

![Screenshot-stream-open](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/Screenshot-stream-open.png)

If you try to create a connected source but the distant **vimix** did not enable sharing on local network, a warning will indicate to do so: 

<img width="500" alt="Screenshot-stream-confirm" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/Screenshot-stream-confirm.png">

## Receive a vimix stream with gstreamer  (command line)

Instead of connecting from another instance of vimix, you can request a stream to vimix using the command line (or a script) by doing the following:

1. Prepare to receive an UDP stream on a given port, e.g. port=9000
    
If vimix settings' P2P codec is JPEG:

       gst-launch-1.0 udpsrc port=9000 caps="application/x-rtp,media=(string)video,encoding-name=(string)JPEG" ! rtpjpegdepay ! queue ! decodebin ! videoconvert ! autovideosink
    
If vimix settings' P2P codec is H264:

       gst-launch-1.0 udpsrc port=9000 caps="application/x-rtp,media=(string)video,clock-rate=(int)90000,encoding-name=(string)H264" ! rtph264depay ! h264parse ! queue ! decodebin ! videoconvert ! autovideosin

2. Send an OSC request to vimix with the `peertopeer` target and by indicating the port

You can e.g. use the oscsend command from the [Lightweight OSC library](https://liblo.sourceforge.io/):

       oscsend 127.0.0.1 7000 /vimix/peertopeer/request i 9000

This launches the streaming of vimix output to the `gst-launch-1.0` receiver. 

To end the streaming, send the OSC request to disconnect:

       oscsend 127.0.0.1 7000 /vimix/peertopeer/disconnect i 9000

To automate the connection to vimix, you can use this [small bash script](https://github.com/brunoherbelin/vimix/blob/master/rsc/osc/vimix_connect.sh) (MacOS and Linux).

## Permissions of network I/O is required in your system

Importantly, the system settings of **vimix** should allow the app to access to the network:

OSX Dialog message (Allow to accept):

<img width="500" alt="reconnectstream" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix osx network.png">

Ubuntu Settings (allow access to network in panel 'Applications' of Ubuntu settings):

<img width="500" alt="reconnectstream" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix ubuntu permissions.png">


# Group of sources

## Session File Source

If you create a source from a session file (*.mix), the _session source_ will render the session as if it was opened in **vimix**.  
> TIP You can also drag&drop a .mix file into the workspace to create a session file source.

![20220804214647753_vmixcapture](https://user-images.githubusercontent.com/60393189/182942773-7d9ab2f6-3d43-4d07-8e89-23b59dc21d79.png)

Special actions on a session source are:
- `Import` all sources from the .mix file into the current session
- `Open` the session as current (close current session)

## Session Group

From any view, you can `Group active sources` from **vimix** `File` menu: 

![manual_group_sources_1](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_group_sources_1.png)

The grouping puts all the sources that were active (inside the Mixing circle) into one group.

:information_source: Note that the global output is not affected by the grouping operation.

:arrow_backward: The reverse operation is to `Expand` the group into sources.

![manual_group_sources_2](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_group_sources_2.png)

From the Layers view, you can combine multiple consecutive sources into one Group:

![manual_group_sources_4](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_group_sources_4.png)

The grouping puts the selected sources (consecutive in Layers view) into one group.

:information_source: The global output might, depending on the blending of sources, be affected by the grouping operation.

![manual_group_sources_5](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_group_sources_5.png)

# Ordering sources

The icons of sources (with initials) on the left bar of **vimix** can be re-ordered for convenience. The order of icons does not affect the rendering in any way.

![manual_order_sources](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_order_sources.png)

# Versioning 

Saving versions inside a session keeps a record of its status at different stages, enabling to come back to previous versions at any time. 

**To save a version**, do `Save & Keep version` from the `Version` section of the `Current session` left panel:

![manual_versions_0](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_versions_0.png)

**To restore a version**, double-click on the version name:

![manual_versions_0](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_versions_1.png)

:information_source: To automatic save a version each time the session is saved (File / Save, Ctrl + S), enable the `Iterative saving` option that is next to the list of versions.

# Image sequence

Creating a source from a sequence of images is done inserting a source of type `Sequence`. Simply open multiple images in one folder (multiple file selection) and validate. 

![manual_sequence](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_sequence_0.png)

* If the list of filenames is correctly numbered in sequence (e.g. 'image01.png', 'image02.png', etc. up to 'image99.png') then an image sequence source can be created directly (option B above).
* If the list of filenames does not allow **vimix** to make a numbered sequence, it still allows to make a video out of the list of filenames as listed in the dialog, typically in alphabetical order (option A above).

When making a video out of a list of filenames, the encoding takes a bit of time and the dialog closes when finished. A source with the produced video recording can then be created:

![manual_sequence](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_sequence_1.png)

# Inputs Mapping

# Ableton Link

