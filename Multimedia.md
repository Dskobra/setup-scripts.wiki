## Codecs

Codecs include the Firefox openh264 and ffmpeg. You can install mesa video acceleration from the rpmfusion guide. I do not include them due to them creating update conflicts. The mesa-va-drivers-freeworld and mesa-vdpau-drivers-freeworld are updated about once a week and have to be rebuilt against the latest version of mesa in fedora. This often leads to some mesa updates from fedora unable to be updated until the rpmfusion components are removed or rpmfusion rebuilds them.

https://rpmfusion.org/Howto/Multimedia?highlight=%28%5CbCategoryHowto%5Cb%29