# Vimix Manifesto

### Open Source

It goes without saying, as you are reading this page on github, that this program is open source (GPL3) and links to several other open source projects (github internal dependencies). The core video playing library is [gstreamer](https://gstreamer.freedesktop.org/), a dynamic community providing a rich set of features for reading and encoding videos, as well as importing live streams from network or devices.

### Video Live

vimix is made for *live performance* and direct manipulation of scenes with several video clips.

Although it can save images and record sequences, it is *not* a video editing software. Plenty of professional and open source software do this very well. You might however discover a new way to make videos *on the fly* which is rich and more spontaneous.

vimix is best used with two computer monitors: one with the user interface, one with the visual output. This visual output is intended to be projected to an audience, e.g. during a live show.

Audio is *not* controlled in vimix. Videos are played without audio, and no sound mixing is performed.
Interfacing with other inputs and cooperation with other softwares (e.g. interactive music) is however encouraged and will be supported via the [OSC](https://en.wikipedia.org/wiki/Open_Sound_Control) protocol or MIDI.

### Less is more

The user interface follows a [philosophy of minimalism](https://www.scientificamerican.com/article/our-brain-typically-overlooks-this-brilliant-problem-solving-strategy/). It favors *simple and direct* operations to an extensive and detailed list of features. Complexity however comes from the richness of the interactions between objects and views: 

As it is rather intended to be used on stage than in the studio, vimix actions are designed to be clearly accessible and visible, and to intuitively lead to the intended behavior. The user interface might not provide all the possible options and features that a video editing software could provide; the videos to be blended and mixed live should be prepared in a video-editing software before use in vimix.

The use of a graphic tablet is encouraged for the manipulation of the user interface. Drawing tablets with a screen are perfect for the job.

### Performance real-time computer graphics

vimix tries to use *minimal* resources for *maximal* graphical output quality. 

OpenGL and GPU rendering is the barebone of vimix graphics engine. Modern OpenGL GPU features (frame buffer objects, pixel buffer objects, GLSL vertex and fragment shading, etc.) are used to let the GPU perform the work as efficiently as possible. The program targets a fixed framerate of 60Hz (v-sync with monitor's vertical refresh). 

Hardware GPU decoding of videos is supported through g-streamer plugins; binary releases under OSX use hardware acceleration native Apple Video Toolbox, and locally compiled Linux binaries support NVidia decoders (unfortunately, the snap enforces to use an ancient version of GStreamer without this support).

Real-time GPU graphics can also be very expressive and artistically rich: vimix tries to bring a little help to the artistic community to make this more accessible. Support for [ShaderToy](https://www.shadertoy.com/) is planned. 

### Multi platform

Primarily developed under Linux, vimix can be compiled for Mac OSX. Packages are provided for these two platforms.
Support for Microsoft Windows should not be a problem; contribution welcome!

