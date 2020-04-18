You can install Piper by either using your distribution's repository (preferred if it exists), using the Flatpak or by building it from source. Piper is packaged for the following distributions:

# Using your distribution's repository

We are aware of the following distributions shipping Piper in their repositories:

* Fedora: `dnf install piper`
* Arch: `pacman -S piper`
* Debian: `sudo apt install piper` (>= Debian 11 / bullseye)
* Ubuntu: `sudo apt install piper` (>= Ubuntu 20.04 / focal, inside universe repository)
* For Ubuntu version older than this you can use [this PPA](https://launchpad.net/~libratbag-piper/+archive/ubuntu/piper-libratbag-git).
* OpenSUSE: `zypper install piper`
* Solus: `eopkg it piper`

If your favorite distribution also ships Piper, please let us know so we can add it to the list here.

# Installing the Flatpak

Piper is also available as a [Flatpak](https://flatpak.org/). For technical reasons, ratbagd cannot be flatpaked yet so users must install [manually](https://github.com/libratbag/libratbag/wiki/Installation). The Piper flatpak requires the latest version of libratbag.

You can find Piper on Flathub [here](https://flathub.org/apps/details/org.freedesktop.Piper).

# Building from source

Install the distribution-specific [build dependencies](https://github.com/libratbag/piper/blob/master/.circleci/config.yml#L4) first.

Piper uses the [meson build system](https://mesonbuild.com/) version 0.42 or later, which in turn uses [ninja](https://ninja-build.org/) to build and install itself. Run the following commands to clone Piper and initialize the build:

```
$ git clone https://github.com/libratbag/piper.git
$ cd piper
$ meson builddir --prefix=/usr/
```

If you run into missing dependencies, see [our FAQ](https://github.com/libratbag/piper/wiki/FAQ#im-missing-some-dependencies) and/or [this blogpost](https://who-t.blogspot.com/2018/07/meson-fails-with-native-dependency-not-found.html).

To build or re-build after code-changes and install, run:

```
$ ninja -C builddir
$ sudo ninja -C builddir install
```

Note: `builddir` is the build output directory and can be changed to any other directory name.