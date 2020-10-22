Here are the features planned for vimix, in random order (not in order of priority, nor in order of complexity)

# I/O of image streams 

* Input from webcams and frame grabbing devices (e.g. decklink)
* Input from screen capture
* Input from a set of images (all images in a folder or sequentially numbered)
* Input from a webpage
* Input and Output over network with common standards: rtmp, rtp, rtsp, etc.
* Input and Output over network with [NDI](https://www.ndi.tv/)
* Output as shared memory / [Syphon](http://syphon.v002.info/)
* Output as an emulated webcam
* Real-time generation of graphics with GLSL [ShaderToy](https://www.shadertoy.com/) code (with code editor)
* Real-time filters in GLSL ShaderToy code: provide a set of common filters (gaussian blur, etc.)

# User interface

* Source View to change UV mapping (crop) and distortions
* Chrono View to synchronize sources and events
* Group of sources; manipulated together in Geometry view, and connected in Mixing view
    * In Mixing view: manipulation of sources within a group can be different (all same, central scale, etc.)
    * In Geometry view: manipulation of sources emulates a global source (bounding box)
* Library: better UI to browse images and videos (with preview) 
* Recording of Snapshots of the scene, and restore it on demand (interpolated) 
* Recording and recall of user action 'snippets'
* Recording and replay of user input: record a (potentially long, 1h or more) live session and replay it (slow or on another computer), e.g. for video encoding afterwards


# Interconnections

* OpenSoundControl protocol to control sources remotely (UDP)
* GPU video decoding (at least for H264)
* GPU video encoding (at least for H264)
* Video-mapping: from simple correction of the projection geometry to the connection with an external video-mapping software

# User support

* Microsoft Windows compilation and packaging
* Documentation
* Video tutorials (Vimeo?)
* Online tutorials
* mutiple language support
 