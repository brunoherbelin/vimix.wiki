# Linux

## Install

**Install Flatpak:**

<a href=https://flathub.org/apps/details/io.github.brunoherbelin.Vimix><img width="200" alt="Get vimix on flatpak" src="https://flathub.org/assets/badges/flathub-badge-i-en.svg"></a> [:chart_with_upwards_trend:](https://klausenbusk.github.io/flathub-stats/#ref=io.github.brunoherbelin.Vimix&interval=365&downloadType=installs%2Bupdates)

     flatpak install flathub io.github.brunoherbelin.Vimix

If you want to get the vimix Beta version [try to create your own Beta flatpak !](https://github.com/brunoherbelin/vimix/tree/master/flatpak)

**Install Snap:**

<a href=https://snapcraft.io/vimix><img width="200" alt="Get vimix on Snap store" src="https://snapcraft.io/static/images/badges/en/snap-store-white.svg"></a>

     snap install vimix

**Install the Debian Ubuntu package:**

     sudo apt install vimix

_NB: the Debian package is stable but not up to date with latest developments._

## Install from Ubuntu Software app 

Search for 'vimix' in the software explorer and choose the origin, Snap (left) or Flatpak (right).

<img width="900" alt="sofwareubuntu" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu snap.png">


## Set App permissions

For snap of deb packages, permissions are set in the system Settings (left). For Flatpak, install [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) to adjust permissions (right):

<img width="900" alt="permissionubuntu" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu permissions.png">

NB: the snap does not allow to enable Shared Memory (if you need SHM, install deb or flatpak package, or compile from source).

## Troubleshoot

### Q: vimix crashes on launch / does not launch
A: Try to reset vimix settings by removing the config file:

    rm -r ~/.config/vimix/



# Mac OSX

## Download

Download latest package from [Github Releases](https://github.com/brunoherbelin/vimix/releases) page.

## Install

Open the DMG package, agree to the license and drop the vimix app to your **Applications** folder

<img width="500" alt="osxlicense" src="https://brunoherbelin.github.io/vimix/images/vimix osx dmg license.png">

<img width="400" alt="osxdmg" src="https://brunoherbelin.github.io/vimix/images/vimix osx dmg.png">


## Set permissions

<img width="300" alt="osxpermissions" src="https://brunoherbelin.github.io/vimix/images/vimix osx network.png">

(Allow to accept)


## Troubleshoot

### Q: vimix crashes on launch / does not launch
A: Try to reset vimix settings by removing the config file:

1. "Go to folder" (shift+command+G) in OSX Finder
1. Enter "/Users/[_username_]/Library/Application Support/vimix" (with your _username_)
1. Delete the folder 'vimix'






