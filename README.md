2025December23

# GNOME Toggle Topbar

![Preview](preview1.png)

### Intro

Toggle the visibility of GNOME topbar with **Control + Super + T**
You can also set custom shortcut using extension settings.

### Installation

The easiest way to install this extension is via the [GNOME Shell Extensions](https://extensions.gnome.org/) website.

### Manual Installation

For manual installation, you need to have **git** and **glib** installed on your system.

```bash

git clone https://github.com/sonersg/gnome-toggle-topbar

mv gnome-toggle-topbar gnome-toggle-topbar@sonersg

mv gnome-toggle-topbar@sonersg ~/.local/share/gnome-shell/extensions/

glib-compile-schemas ~/.local/share/gnome-shell/extensions/gnome-toggle-topbar@sonersg/schemas

gnome-extensions enable gnome-toggle-topbar@sonersg

```

⚠️ **You may have to log out and in!**

#### To Compile Schema with NIX Package Manager

```bash
nix-shell -p glib --run "glib-compile-schemas ~/.local/share/gnome-shell/extensions/gnome-toggle-topbar@sonersg/schemas"
```

### My Other GNOME Extensions

[Desktop Analog Clock](https://extensions.gnome.org/)
[Transparent Windows](https://extensions.gnome.org/)
[Hide Topbar](https://extensions.gnome.org/)
