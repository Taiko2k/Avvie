
<img src="https://user-images.githubusercontent.com/17271572/65824200-63a78800-e2c1-11e9-84c9-d2ad8cc97526.png" align="left" height="157px" hspace="0px" vspace="20px">

## Avvie!

A utility for quickly cropping images. Designed to be faster than the time it takes to locate the crop tool in GIMP.
<br><br>

## Features

<img src="https://user-images.githubusercontent.com/17271572/152432007-e158b870-da70-4bf5-b47f-718a87d49484.png" hspace="0px" vspace="0px" height="300px" align="right">

 - Quickly crop square images for avatars
 - Crop desktop wallpapers from photos
 - Scale images to preset output sizes
 - Support for lossless JPEG cropping (added in v2.4)
 - Quick saving
 - And more handy features

<br><br><br><br>

## Usage tips

 - You can import by drag and drop from your Pictures folder
 - Click the thumbnail preview to toggle between ***square*** and ***circle***. The output will still be square unless associated setting is also enabled in preferences.
 - Hold <kbd>Shift</kbd> to move the selection rectangle slowly
 - Tap <kbd>Ctrl</kbd> to enter free rectangle mode
 - You can type a custom ratio into the entry field next to the "Custom" option e.g. `4:3`, then press Enter.
 - You can also type a custom crop resolution into that same field, e.g. `300,500`.
 - If exporting for your Steam profile, select the "Downscale Max 184x184" option for a better quality upload.
 - **[Permission workaround]** Run `sudo flatpak override com.github.taiko2k.avvie --filesystem=host` to allow drag and drop from all file locations.

## Install
Flatpak is the recommended way to install Avvie. You can get the latest version from flathub by clicking the button below.

<a href='https://flathub.org/apps/details/com.github.taiko2k.avvie'><img width='240' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-i-en.png'/></a>

### Third Party Packages
You may also be able to obtain Avvie from your distribution's package manager. Note these packages are maintained independently and thus may differ from the official version on Flathub. Please report any issues experienced to the package maintainer.

[![Packaging status](https://repology.org/badge/vertical-allrepos/avvie.svg)](https://repology.org/project/avvie/versions)

## Build from source
The easiest way to build is by cloning this repo with GNOME Builder. It will automatically resolve all relevant flatpak SDKs automatically. You can then export the bundle if you wish.

Alternatively, clone the repo and use the following commands to build with meson.
```
meson builddir --prefix=/usr/local
sudo ninja -C builddir install
```

To build a flatpak from the command line, use the following commands.
```
flatpak-builder --user --install flatpak-builddir com.github.taiko2k.avvie.json
flatpak run com.github.taiko2k.avvie
```

## Optional image generator

Click **Generate image** in the header to open a new image. Export your current crop first. The feature is off by default. For example, install
[Pixel Studio](https://github.com/blovett80/pixel-creative-plugins/tree/main/studio)
for PixelDojo and PixelRouter. Use a source install with Python 3.10+ and Tk.
Run this in the same terminal before starting the editor.

```sh
export AVVIE_GENERATOR="$HOME/PixelStudio/generate.py"
```

Only configure a trusted script. It runs with your permissions using the
editor's Python interpreter in isolated mode. The editor sends no document
or credentials. Enter a prompt and matching key in the companion. Your
selected provider receives these details and live requests can cost money.
Keep the job ID to resume interrupted work. Closing without a result leaves
the editor unchanged.

Other scripts can use the same interface. Supply an absolute Python script
path. Print one absolute PNG, JPEG or WebP path in the same directory to
standard output, or print nothing to cancel. Exit nonzero on failure.
