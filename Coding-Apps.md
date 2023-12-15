## Codecs

Codecs include the Firefox openh264, ffmpeg and mesa video acceleration.

### Newer Intel
`sudo dnf install intel-media-driver` or `sudo rpm-ostree install intel-media-driver` (kinoite)


### Older Intel
`sudo dnf install libva-intel-driver` or `sudo rpm-ostree install libva-intel-driver` (kinoite)

These were taken from the rpmfusion how to guides. Note I dont use' intel and they aren't noted which is considered older or newer intel cpus.