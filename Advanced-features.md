# Share vimix on local network

When connected to a local network, all instances of **vimix** can communicate together, e.g., streaming their output to another **vimix** running on another computer.

![manual_newsource_3](https://brunoherbelin.github.io/vimix/images/manual_newsource_3.png)

To enable streaming of the output to other **vimix**, enable 'Share on local network' from the output window:

![Screenshot-stream-out](https://brunoherbelin.github.io/vimix/images/Screenshot-stream-out.png)

To receive the stream into another **vimix**, create a 'Connected' source and select the name of the **vimix** stream: 
> TIP: if the connection is lost, clic "Reconnect" on the source panel.

![Screenshot-stream-open](https://brunoherbelin.github.io/vimix/images/Screenshot-stream-open.png)

If you try to create a connected source but the distant **vimix** did not enable sharing on local network, a warning will indicate to do so: 

<img width="500" alt="Screenshot-stream-confirm" src="https://brunoherbelin.github.io/vimix/images/Screenshot-stream-confirm.png">

## Permissions of network I/O is required in your system

Importantly, the system settings of **vimix** should allow the app to access to the network:

OSX Dialog message (Allow to accept):

<img width="500" alt="reconnectstream" src="https://brunoherbelin.github.io/vimix/images/vimix osx network.png">

Ubuntu Settings (panel 'Applications' in Ubuntu settings):

<img width="500" alt="reconnectstream" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu permissions.png">


# Group of sources

## Session File Source

If you create a source from a session file (*.mix), the source will render the session as if it was opened in vimix.  
> TIP You can also drag&drop a .mix file into the workspace to create a session file source.

![20220804214647753_vmixcapture](https://user-images.githubusercontent.com/60393189/182942773-7d9ab2f6-3d43-4d07-8e89-23b59dc21d79.png)

Special actions on a session source are:
- import all sources from the .mix file into the current session
- open the session as current (replace current session)

## Session Group

From any view, you can combine all active sources into one Group: 

![manual_group_sources_1](https://brunoherbelin.github.io/vimix/images/manual_group_sources_1.png)

:information_source: Note that the global output is not affected by the grouping operation.

![manual_group_sources_2](https://brunoherbelin.github.io/vimix/images/manual_group_sources_2.png)

From the Layers view, you can combine multiple consecutive sources into one Group:

![manual_group_sources_4](https://brunoherbelin.github.io/vimix/images/manual_group_sources_4.png)

:information_source: The global output might, depending on blending of sources, be affected by the grouping operation.

![manual_group_sources_5](https://brunoherbelin.github.io/vimix/images/manual_group_sources_5.png)

## Session File Source

# Versioning 

# Inputs Mapping

# Ableton Link

