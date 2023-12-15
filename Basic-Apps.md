## Basic Apps

### Kate/Gwenview

For some reason the basic image viewer Gwenview isn't installed by default in Kinoite. This provides an option to install it along with Kate a more advanced text editor then Kwrite.

### XFCE Plugins

This installs xarchiver, menulibre, flatpak (not preinstalled in fedora xfce spin) , mugshot (for login pictures. It's not available in fedora/rpmfusion so it downloads it and builds it) and the group pattern for "Extra Plugins for Xfce panel". Also installs MissionCenter from flathub a more advanced system monitor app.


### Corectrl

Advanced tuning control software for AMD CPUs/GPUs. Please follow the wiki here to set it up.

https://gitlab.com/corectrl/corectrl/-/wikis/Setup

`polkit.addRule(function(action, subject) {
    if ((action.id == "org.corectrl.helper.init" ||
         action.id == "org.corectrl.helperkiller.init") &&
        subject.local == true &&
        subject.active == true &&
        subject.isInGroup("INSERT_GROUP_NAME")) {
            return polkit.Result.YES;
    }
});`

Save this as `/etc/polkit-1/rules.d/90-corectrl.rules` and replace the line INSERT_GROUP_NAME with your group name. Typically if it's a personal computer it will be your username.

### AMD GPUs

Lastly edit using vim, nano or kwrite/kate (without sudo for the latter 2 as they are designed to not be run as root and simply request the password when saving) and look for `GRUB_CMDLINE_LINUX`. Add after, but before the last parenthesis of "rhgb quiet" the line `amdgpu.ppfeaturemask=0xffffffff`. The finished line should look like this. `GRUB_CMDLINE_LINUX="rhgb quiet amdgpu.ppfeaturemask=0xffffffff"
`


### Nvidia

Nvidia is pretty straight forward. Run `sudo nvidia-xconfig` to create the configuration file and 
`sudo nvidia-xconfig --cool-bits=4` to enable the fan control in the nvidia-settings app. Reboot and done.


