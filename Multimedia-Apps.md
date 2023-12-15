## Codecs

Codecs include the Firefox openh264, ffmpeg and amd mesa video acceleration.

### Nvidia
`sudo dnf install nvidia-vaapi-driver` or `sudo rpm-ostree install nvidia-vaapi-driver` (kinoite)

Note this is a wrapper as nvidia doesn't support vaapi. 

### Newer Intel
`sudo dnf install intel-media-driver` or `sudo rpm-ostree install intel-media-driver` (kinoite)


### Older Intel
`sudo dnf install libva-intel-driver` or `sudo rpm-ostree install libva-intel-driver` (kinoite)

These were taken from the rpmfusion how to guides. Note I dont use' intel and they aren't noted which is considered older or newer intel cpus. So may need to try both and see which one works for your hardware.

source: https://rpmfusion.org/Howto/Multimedia?highlight=%28%5CbCategoryHowto%5Cb%29

### VLC
Scripts use the flatpak version which is more up to date and it includes dvd playback (libdvdcss) without having to resort to the rpmfusion tainted repo.

https://discourse.flathub.org/t/does-libdvdcss2-come-with-the-vlc-flatpak/4034


### OBS Studio
Scripts use the flatpak version which is officially supported by the OBS Project.
"OBS Studio is officially distributed as a Flatpak on Flathub and a PPA for Ubuntu 20.04 and newer."
https://obsproject.com/download#linux