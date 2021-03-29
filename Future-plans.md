Here are the features planned for vimix, in random order (not in order of priority, nor in order of complexity)

# I/O of image streams 

* Input from a set of images (all images in a folder or sequentially numbered)
* Input from a webpage ? 
* Input from phone as webcam (like droidcam)
* Input and Output over network with [NDI](https://www.ndi.tv/)
* Output as shared memory / [Syphon](http://syphon.v002.info/)
* Real-time generation of graphics with GLSL [ShaderToy](https://www.shadertoy.com/) code (with code editor)
* Real-time filters in GLSL ShaderToy code: provide a set of common filters (gaussian blur, etc.)
* Export session with relocated videos (zip?)

# User interface

* Side-by-side views (allow two views simultaneously)
* 'Chrono' View to synchronize sources and events
* Library: better UI to browse images and videos (with preview) 
* Recording of Snapshots of the scene, and restore it on demand (interpolated) 
* Recording and recall of user action 'snippets'
* Recording and replay of user input: record a (potentially long, 1h or more) live session and replay it (slow or on another computer), e.g. for video encoding afterwards


# Interconnections

* OpenSoundControl protocol to control sources remotely (UDP)
* MIDI protocol to sync with other apps
* GPU video encoding (at least for H264) [done for OSX: TODO for Linux]
* Video-mapping: from simple correction of the projection geometry to the connection with an external video-mapping software

# User support

* Microsoft Windows compilation and packaging
* Documentation 
* More Video tutorials on https://vimeo.com/vimix
* mutiple language support
* GPL License headers on all src files
