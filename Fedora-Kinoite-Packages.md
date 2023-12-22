List of non flatpak related packages the script installs and why over flatpak.

## Basic Desktop Apps

## Corectrl
No flatpak available

## Nvidia Driver
No flatpak available and likely never will be due to being a kernel module.

## Internet Apps

### Brave Browser
Flatpaks are currently not compatible with the host connector such as gnome-browser-connector or plasma-browser-integration. Host connectors allows the web browser to communicate with the desktop using apps such as gs connect or kde connect. These apps allow things like media player integration in the tray and communication with the kde connect phone app to pause/play media in your browser from your phone.

## Multimedia Apps

### k3b

No flatpak available.


## Coding Apps

###  Language Tools, VIM and GitHub Desktop
These are largely distro provided and built. For VIM it requires running `flatpak run org.vim.Vim` from the terminal. While you could easily make an alias it is just easier to install as a non flatpak as it is often used for editing configuration files. Lastly github desktop logging in has largely been an issue least for me and appears i'm not the only one.
https://github.com/shiftkey/desktop/issues/759