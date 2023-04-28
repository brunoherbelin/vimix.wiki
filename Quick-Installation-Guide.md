# Linux

## Install

Install flatpak (recommended for latest releases):

[![Get it from flathub](https://flathub.org/assets/badges/flathub-badge-en.svg)](https://flathub.org/apps/details/io.github.brunoherbelin.Vimix)

    ~$ flatpak install flathub io.github.brunoherbelin.Vimix

[:chart_with_upwards_trend:](https://klausenbusk.github.io/flathub-stats/#ref=io.github.brunoherbelin.Vimix&interval=365&downloadType=installs%2Bupdates)

Install Snap (should also be up to date):

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/vimix)

    ~$ sudo apt install vimix

## Install from Ubuntu Software app 

Search for 'vimix' in the software explorer and choose the origin (Flathub, snap or Ubuntu) 

<img width="500" alt="sofwareubuntu" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu snap.png">


## Set App permissions


For snap of deb packages, permissions are set in the central Settings, e.g. for Ubuntu :

<img width="400" alt="permissionubuntu" src="https://brunoherbelin.github.io/vimix/images/vimix ubuntu permissions.png">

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






