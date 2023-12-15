# Steam
Scripts use rpmfusion for normal Fedora spins while on Kinoite installs the flatpak version of steam and gamescope. As of late I've had ran into multiple dependency issues with steam on a fresh install.

## Enable Windows Games
Under settings select "Compatibility" and toggle "Enable Steam Play for all other titles". You may also use ProtonUp-Qt to download the latest community build of Proton (the compatibility tools for running Windows games). These are updated more frequently then Valves version as they tend to like to test it very thoroughly. Often these will include support for the latest games (for example Diablo IV public beta supported was added the same day) or experimental fixes.

## Steam bugs

### Steam doesn't open, closes right away or crashes during download
A while back ago a bug was found with the embedded version of chromium that Steam uses for it's interface. On first run Steam may crash right after building the pins, crash during download or just not open. You'll have to run it from the terminal with `steam %U` or `flatpak run com.valvesoftware.Steam` and after logging in click "Steam" in upper left and settings and toggle off the below and restart steam.

`Enable GPU accelerated rendering in web views (requires restart)`
`Enable hardware video decoding, if supported (requires restart)`

https://github.com/flathub/com.valvesoftware.Steam/issues/1139

# Mangohud
## GoOverlay
GoOverlay provides a graphical way to configure and enable Mangohud fps meter for all games.
# Lutris
Scripts use the flatpak version of Lutris as it's officially supported and provides a more up to date experience. Much like Steam with ProtonUp-Qt you can use it to download newer and older versions of the community version of proton for Lutris. Just change Steam in the drop-down box to Lutris and select "Add version". _**IT IS ABSOLUTELY CRITICAL YOU ONLY USE THE VERSIONS WITH "LoL" OR "lol" IN THE NAME FOR LEAGUE OF LEGENDS. AGAIN THESE ARE CUSTOM PATCHED ONLY FOR LEAGUE OF LEGENDS.**_


By default newer versions of Lutris download the latest version, but there is a short delay (few hours or a day). It also applies the latest version to all games. Unfortunately as far as I'm aware it can't be disabled.

# Discord
Scripts use the flatpak version of Discord as it's been made official.

https://www.gamingonlinux.com/2023/10/discord-for-linux-gets-flathub-verified/

## Discover Overlay
Discover Overlay is included for showing who's talking in a discord channel as Discord overlay is not supported on Linux.

# Minecraft
Script downloads the official minecraft launcher and saves it to the desktop. This version downloads java automatically, but unlike the flatpak version it does store and remember your login info. The flatpak version only remembers the account and requires the password on every launch.