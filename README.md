# kDrive flatpak

## Flatpak infos

This is a fork making kDrive compatible with flatpak.


Somethings are a little cursed and probably won't work well. Feel free to open an issue if you encounter one!

By default, only folders in home directory can be synchronized. You need to manually add other directories to the sandbox (using Flatseal for example) if you want to sync your files to another folder in your PC. You can also just give it access to all your system files, this works too.

The built flatpak are available on the [releases page](https://github.com/Persson-dev/desktop-kDrive/releases).

## Build commands

```sh
flatpak-builder builddir com.infomaniak.kdrive.yaml --user --repo=repo --install-deps-from=flathub --force-clean # Build flatpak app
flatpak build-bundle ./repo kDrive.flatpak com.infomaniak.kdrive --runtime-repo=https://dl.flathub.org/repo/flathub.flatpakrepo # Build flatpak bundle
```
