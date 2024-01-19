## Codecs

Codecs include the Firefox openh264 and ffmpeg. You can install mesa video acceleration from the rpmfusion guide. I do not include them due to them creating update conflicts. The mesa-va-drivers-freeworld and mesa-vdpau-drivers-freeworld are updated about once a week and have to be rebuilt against the latest version of mesa in fedora. This often leads to some mesa updates from fedora unable to be updated until they are removed or rpmfusion rebuilds them.

### Nvidia
`sudo dnf install nvidia-vaapi-driver` or `sudo rpm-ostree install nvidia-vaapi-driver` (kinoite)

Note this is a wrapper as nvidia doesn't support vaapi. 

### Newer Intel
`sudo dnf install intel-media-driver` or `sudo rpm-ostree install intel-media-driver` (kinoite)


### Older Intel
`sudo dnf install libva-intel-driver` or `sudo rpm-ostree install libva-intel-driver` (kinoite)

These were taken from the rpmfusion how to guides. Note I dont use' intel and they aren't noted which is considered older or newer intel cpus. So may need to try both and see which one works for your hardware.

source: https://rpmfusion.org/Howto/Multimedia?highlight=%28%5CbCategoryHowto%5Cb%29