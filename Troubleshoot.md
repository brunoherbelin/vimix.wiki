# Q & A

## Q: vimix crashes on launch / does not launch

First, thanks for making sure you have the [latest version](https://github.com/brunoherbelin/vimix/releases).
Under Linux, try with [Flatpak or Snap](https://github.com/brunoherbelin/vimix/wiki/Quick-Installation-Guide).

A: Try to reset vimix settings by removing the config file:

**Linux;**

      rm -r ~/.config/vimix/

**OSX;**

1. "Go to folder" (shift+command+G) in OSX Finder
1. Enter "/Users/[_username_]/Library/Application Support/vimix" (with your _username_)
1. Delete the content of the folder 'vimix'


## Q: Playing a video backward does not work, e.g. with loop mode set to 'Bounce'
A: Try to switch to software decoding, or re-encode your video

- In the left panel properties of a video source, choose 'Software only' for Decoding.
- Reencode your video:

      ffmpeg -i input.mp4  -g 1 output.mp4

Running this on your input video will re-encode the video with every frame as a key frame, and this should make the backward playing and bouncing work without problem.


## Q: There are warning or error message for Wayland under Linux
A: Do not use Wayland, set your desktop to run X11

Although progressively replacing X11, Wayland does not yet offer all features needed. Typically, hardware acceleration of nvidia GPU does not seem effective (low FPS) and placement of windows is not allowed.


