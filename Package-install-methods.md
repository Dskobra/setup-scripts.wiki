There's 2 major package formats rpm (fedora, suse, red hat etc) and deb (Debian, Ubuntu Linux Mint etc). Aside from that we have Flatpak/Snap (ubuntu mostly).


According to [Wikipedia](https://en.wikipedia.org/wiki/Flatpak)
>Flatpak is a [utility](https://en.wikipedia.org/wiki/Software_utility) for [software deployment](https://en.wikipedia.org/wiki/Software_deployment) and [package management](https://en.wikipedia.org/wiki/Package_management) for [Linux](https://en.wikipedia.org/wiki/Linux). It is advertised as offering a [sandbox](https://en.wikipedia.org/wiki/Sandbox_(computer_security)) environment in which users can run [application software](https://en.wikipedia.org/wiki/Application_software) in isolation from the rest of the system.[[5]](https://en.wikipedia.org/wiki/Flatpak#cite_note-5)[[6]](https://en.wikipedia.org/wiki/Flatpak#cite_note-lwn-app-sandbox-revisited-6) Flatpak was known as [xdg](https://en.wikipedia.org/wiki/Freedesktop.org)-app until 2016.[[7]](https://en.wikipedia.org/wiki/Flatpak#cite_note-7) 

tldr; flatpak is a way to install programs for various Linux distros without having to test/repackage them for each distro. Most packages flatpak is the default package format aside from the development section and few apps listed at the bottom of this page.

**Note: Packages are marked with [n] for native, [f] flatpak and [o] for appimages, prebuilt binaries etc.**

## flatpak

### Pros
* Some developers officially support the flatpak release. Discord, OBS Studio and Lutris are verified ones.
* Flathub is community maintained and therefore is able to provide full codec support with ffmpeg and mesa (amd hardware video acceleration) without fear of litigation. Companies like [Red Hat](https://www.phoronix.com/news/Fedora-Disable-Bad-VA-API) have to provide [reduced codec support](https://discussion.fedoraproject.org/t/difference-between-ffmpeg-free-and-ffmpeg-libs/74311/2) to avoid legal issues.

### Cons
* Drivers, kernel modules etc can't be delivered this way.
* Some apps like Intellij Idea are unable to see the system openjdk despite having system permissions enabled.
* Firefox and Chrome based browsers that have either Gnome Shell Integration or Plasma Integration installed are unable to connect to the native host connector. That simply means you won't get things like notifications or ability to pause/stop media playback from the desktop or install gnome extensions (you can still install from fedora/debian repos or manually copy them into `~/.local/share/gnome-shell/extensions/`

## deb/rpm

### Pros
* Packaged for your distro.
* Better system integration.
* No fiddling with extra permissions.

### Cons
* Requires an active maintainer. Packages in Fedora/rpmfusion and Debian often are not the original authors and push updates when they can. This means updates might be slower or bit behind on releasing updates. Not really a major con, but sometimes this causes people to fill out bug reports thats been fixed by the original author just not in the distros version.
* Might require setting up a 3rd party repository like rpmfusion or enabling contrib non-free on Debian. Also if you download a deb/rpm package online you likely won't get updates unless there's instructions for enabling a repository.

## Non-Flatpak/deb/rpm
Following are provided as either appimages or prebuilt and compressed in a zip or tar.gz/xz file.

* WoWUp
* Warcraft Logs 
* Weak Auras Companion
* NetBeans
* Intellij Idea Community Edition
* Pycharm Community Edition

Nodejs is also provided with the nvm script.