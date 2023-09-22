![logo](assets/logo.png "okki-status logo")

# What is okki-status?

okki-status is a lightweight status bar written in Go for the Sway tiling window manager.

This wiki aims to help you get started with setting up and using the status bar.


# Installation

You can install the application either via the pre-built packages, or by building manually.

## Packages

### Arch Linux Package

You can install the [package](https://aur.archlinux.org/packages/okki-status) from AUR using your favorite helper. For example:

```
yay -Sy okki-status
```

## Manual Installation

  1. navigate to the [releases page](https://git.okki.hu/garric/okki-status/releases) and locate the release you want to install
  2. download the source (`.tar.gz` or `.zip`)

```
wget https://git.okki.hu/garric/okki-status/archive/v3.0.0.tar.gz
```

  3. extract the archive & change into the source directory

```
tar -xvf v3.0.0.tar.gz
cd okki-status
```

  4. use `make` to build and install the application:

```
sudo make clean install
```

# Verify your installation

After successfully installing, you should have the following files available on your system:

| File                            | Description                 |
| ------------------------------- | --------------------------- |
| `/usr/bin/okki-status`          | the main binary             |
| `/usr/bin/okki-refresh`         | external refresh utility    |
| `/etc/okki-status/config.yaml`  | system-wide config          |
| `/etc/okki-status/example.yaml` | full-fledged config example |


# Next steps

[Next: Configuration](Configuration.md)
