# Linux

## Install Flatpak

<a href=https://flathub.org/apps/details/io.github.brunoherbelin.Vimix><img width="200" alt="Get vimix on flatpak" src="https://flathub.org/assets/badges/flathub-badge-i-en.svg"></a> [:chart_with_upwards_trend:](https://klausenbusk.github.io/flathub-stats/#ref=io.github.brunoherbelin.Vimix&interval=365&downloadType=installs%2Bupdates)

     flatpak install flathub io.github.brunoherbelin.Vimix

If you want to get the vimix Beta version [try to create your own Beta flatpak !](https://github.com/brunoherbelin/vimix/tree/master/flatpak)

_NB: In case of any problem with the installation or with vimix at runtime, first make sure all packages are up-to-date:_

     flatpak update

## Install Snap

<a href=https://snapcraft.io/vimix><img width="200" alt="Get vimix on Snap store" src="https://snapcraft.io/static/images/badges/en/snap-store-white.svg"></a>

     snap install vimix

_NB: Snap packages cannot register new file types: to have *.mix* and *.lix* files recognized by your file explorer, install the vimix file types once;_

    xdg-mime install --novendor /snap/vimix/current/usr/share/mime/packages/io.github.brunoherbelin.Vimix.xml

## Install the Debian Ubuntu package

     sudo apt install vimix

_NB: the Debian package is stable but not up to date with latest developments._

## Install from Ubuntu Software app 

Search for 'vimix' in the software explorer and choose the origin, Snap (left) or Flatpak (right).

<img width="900" alt="sofwareubuntu" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix ubuntu snap.png">


## Set App permissions

Following recommended security policies, default permissions of vimix do not allow access to your home folder. 
Run these commands to provide access to your home directory;

#### Snap (see [documentation on interfaces](https://snapcraft.io/docs/interface-management))

    snap connect vimix:home

#### Flatpack (see [documentation on application requirements](https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak-override))

    flatpak override --user --filesystem=home io.github.brunoherbelin.Vimix


For snap or deb packages, permissions can also be set in the system Settings (left). For Flatpak, you can install [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) to adjust permissions (right):

<img width="900" alt="permissionubuntu" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix ubuntu permissions.png">

Please not that the sandboxing mechanism of the snap package prevents vimix from accessing shared memory and capturing screenshots of apps that are not also installed from a snap packages. 


# Mac OSX

## Download

Download latest package from [Github Releases](https://github.com/brunoherbelin/vimix/releases) page.

## Install

Open the DMG package, agree to the license and drop the vimix app to your **Applications** folder

<img width="500" alt="osxlicense" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix osx dmg license.png">

<img width="400" alt="osxdmg" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix osx dmg.png">


## Set permissions

<img width="300" alt="osxpermissions" src="https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/vimix osx network.png">

(Allow to accept)


