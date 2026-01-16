# How to Install `waypanel`

**_Latest Wayfire and Pywayfire is required_**

##### if using wayfire: configure wayfire.ini

Ensure the following plugins are enabled in your ~/.config/wayfire.ini:

    [core]

    plugins = ipc ipc-rules stipc scale

##### install pywayfire

    git clone https://github.com/WayfireWM/pywayfire
    cd pywayfire
    sh install

##### Archlinux deps:

    sudo pacman -S gtk4-layer-shell gobject-introspection vala playerctl python-gobject wayland-protocols ninja mesa playerctl libadwaita bluez-tools wl-clipboard

##### Fedora Deps:

    sudo dnf install gtk4 gtk4-layer-shell-devel.x86_64 gobject-introspection vala playerctl python3-gobject ninja libadwaita bluez-tools python3-uv.noarch python-devel wl-clipboard

##### Ubuntu Deps:

    sudo apt install libgtk-4-dev libgtk4-layer-shell-dev gobject-introspection valac playerctl python3-gi ninja-build libadwaita-1-dev bluez-tools python3-dev python3.13-venv wl-clipboard

## install `waypanel`

#### Remove any existing configuration from ~/.config/waypanel and ~/.local/share/waypanel for a fresh install.

    git clone https://github.com/killown/waypanel.git
    cd waypanel
    python run.py # This will set up the venv automatically and run the panel


#### More install options:

###### install from AUR
    yay -S waypanel-git

###### install from flatpak
    git clone https://github.com/killown/waypanel.git
    cd waypanel/stage/flatpak
    sh install-run.sh