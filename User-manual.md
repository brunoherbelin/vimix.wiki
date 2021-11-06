# vimix Graphical User Manual

## Mixing Interface overview

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_general_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_general_1.png)

Application Settings 

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_general_2.png)

The 4 views 

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_general_3.png)

## Create and add sources

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_newsource_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_newsource_1.png)

Various types of sources

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_newsource_2.png)

Connecting vimix-to-vimix : stream and connect 

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_newsource_3.png)

## Mixing View : control opacity

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_mixin_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_mixin_1.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_mixin_2.png)

## Geometry View : place and move sources

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_1.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_2.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_3.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_4.png)

## Layers View : bring to front or back

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_layer_0.png)

Layers define workspaces linked to the geometry view

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_geometry_5.png)


## Texturing View : crop, repeat and apply masks

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_1.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_2.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_3.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_4.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_appearance_5.png)


## Transition View : smooth session loading

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_transition_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_transition_1.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_transition_2.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_transition_3.png)

## Source configuration panel

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_filters_0.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_filters_1.png)

## Media player : control playback of media

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_media_player_1.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_media_player_2.png)
![screenshot](https://brunoherbelin.github.io/vimix/images/manual_media_player_3.png)

## Record stream

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_mixing_4.png)

## Snapshots: session within a session

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_transition_4.png)

## Stream share : connect vimix on the network (vimix version >= 0.4)

On one computer, open the output window and "Accept connections' in the Stream menu:

<img width="500" alt="acceptconnection" src="https://brunoherbelin.github.io/vimix/images/Screenshot-stream-out.png">

On another computer in the same network (connected in wifi or ethernet to same router), create a new "Connected" source with the name of the corresponding stream (vimix network ID):

<img width="400" alt="createconnectionsource" src="https://brunoherbelin.github.io/vimix/images/Screenshot-stream-open.png">

If the connection is lost, enter into the source editing pannel and choose "Reconnect":

<img width="250" alt="reconnectstream" src="https://brunoherbelin.github.io/vimix/images/Screenshot-stream-confirm.png">


NB: Make sure your firewall and system accepts incoming connections

OSX Dialog message (Allow to accept)

<img width="300" alt="reconnectstream" src="https://brunoherbelin.github.io/vimix/images/vimix osx network.png">

Ubuntu (Permission panel in snap store)

<img width="300" alt="reconnectstream" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu permissions.png">


## Stream share : emulate webcam under linux (v4l2loopback)

![screenshot](https://brunoherbelin.github.io/vimix/images/manual_v4l2.png)