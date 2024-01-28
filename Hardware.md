### AMD CPUS/GPUs with Corectrl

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

Lastly edit using vim, nano or kwrite/kate (without sudo for the latter 2 as they are designed to not be run as root and simply request the password when saving) and look for `GRUB_CMDLINE_LINUX`. Add after, but before the last parenthesis of "rhgb quiet" the line `amdgpu.ppfeaturemask=0xffffffff`. The finished line should look like this. `GRUB_CMDLINE_LINUX="rhgb quiet amdgpu.ppfeaturemask=0xffffffff"
`


Full instructions here.
https://gitlab.com/corectrl/corectrl/-/wikis/Setup


### Nvidia

Nvidia is pretty straight forward. Run `sudo nvidia-xconfig` to create the configuration file and `sudo nvidia-xconfig --cool-bits=4` to enable the fan control in the nvidia-settings app. Reboot and done.

Note: Kinoite users will need to restart once to enable the new layer for the driver and again after running nvidia-xconfig.


### Cheese
gtk based app for creating pictures/videos with your camera.

### Kamoso
qt based app for creating pictures/videos with your camera.