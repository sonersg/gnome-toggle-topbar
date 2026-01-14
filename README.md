2025December23

# GNOME Toggle Topbar

### Intro

Toggle the visibility of GNOME topbar with **Control + Super + T**
In future, you may be able to set custom shortcut using extension settings, or maybe not.

### Installation

The easiest way to install this extension is via the [GNOME Shell Extensions](https://extensions.gnome.org/) website.

### Manual Installation

For manual installation, you need to have **git** and **glib** installed on your system.

```bash

git clone https://github.com/sonersg/gnome-toggle-topbar

mv gnome-toggle-topbar gnome-toggle-topbar@sonersg.ext

mv gnome-toggle-topbar@sonersg.ext ~/.local/share/gnome-shell/extensions/

glib-compile-schemas ~/.local/share/gnome-shell/extensions/gnome-toggle-topbar@sonersg.ext/schemas

gnome-extensions enable gnome-toggle-topbar@sonersg.ext

```

⚠️ **You may have to log out and in!**

#### To Compile Schema with NIX Package Manager

```bash
nix-shell -p glib --run "glib-compile-schemas ~/.local/share/gnome-shell/extensions/gnome-toggle-topbar@sonersg.ext/schemas"
```

### My Other GNOME Extensions

- [Desktop Analog Clock](https://extensions.gnome.org/extension/9050/desktop-analog-clock/)
- [Hide Topbar](https://extensions.gnome.org/extension/9031/hide-topbar/)
- [Transparent Windows](https://extensions.gnome.org/extension/9027/transparent-windows/)
