
## Internet Apps

### Dropbox
Scripts use the flatpak version of dropbox over the rpmfusion version. The packaged version at times has been broken and plugins deprecated (caja-dropbox). One of the biggest issues I've had is on KDE the tray icon flashes endlessly, fails to display connection status. The flatpak version doesn't seem to have these problems. https://discussion.fedoraproject.org/t/official-dropbox-package-doesnt-install-in-fedora-37/69314

### Transmissionbt
Flatpak version is more up to date.

## Multimedia Apps

### VLC Media Player
Scripts use the flatpak version which is more up to date and it includes dvd playback (libdvdcss) without having to resort to the rpmfusion tainted repo.

https://discourse.flathub.org/t/does-libdvdcss2-come-with-the-vlc-flatpak/4034

### OBS Studio
Scripts use the flatpak version which is officially supported by the OBS Project. "OBS Studio is officially distributed as a Flatpak on Flathub and a PPA for Ubuntu 20.04 and newer." https://obsproject.com/download#linux

## Gaming Apps
### Lutris
Scripts use the flatpak version of Lutris as it's officially supported and provides a more up to date experience. Much like Steam with ProtonUp-Qt you can use it to download newer and older versions of the community version of proton for Lutris. Just change Steam in the drop-down box to Lutris and select "Add version". _**IT IS ABSOLUTELY CRITICAL YOU ONLY USE THE VERSIONS WITH "LoL" OR "lol" IN THE NAME FOR LEAGUE OF LEGENDS. AGAIN THESE ARE CUSTOM PATCHED ONLY FOR LEAGUE OF LEGENDS.**_


By default newer versions of Lutris download the latest version, but there is a short delay (few hours or a day). It also applies the latest version to all games. Unfortunately as far as I'm aware it can't be disabled.

# Discord
Scripts use the flatpak version of Discord as it's been made official.

https://www.gamingonlinux.com/2023/10/discord-for-linux-gets-flathub-verified/

## LibreOffice
Scripts use the flatpak version as it's generally more up to date.

## QOwnNotes
Same as LibreOffice flatpak version gets more frequent updates.

## Geany
Scripts use the flatpak version of Geany as fedora only includes the older 1.38 (as of this writing). The latest is 2.0.

## GtkHash
Scripts use the flatpak provided one as it's slightly more up to date.
