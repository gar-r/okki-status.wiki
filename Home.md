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

In order to build okki-status, you will need to have Go installed on your system. You can verify if you have a working Go installation by running the `go version` command. Once this is verified, you can proceed with the install steps:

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



At this point you can start okki-status from the command line to verify if it's working properly with the built-in default configuration:

```
$ /usr/bin/okki-status
{"version":1,"click_events":true}
[[{"full_text":"2023-09-23 10:36:12","name":"clock"}]
,[{"full_text":"2023-09-23 10:36:13","name":"clock"}]
,[{"full_text":"2023-09-23 10:36:14","name":"clock"}] 
```

As you can see it will start printing the date&time on the console. You can stop it with `CTRL-C`.

# Configure Sway

Now you will want to modify your sway configuration to use okki-status as the status bar.
You can do this in the `bar {...}` block. Refer to the [official sway documentation](https://github.com/swaywm/sway/wiki#swaybar-configuration) for details. Below is a simple example, that works well with the built-in configuration and example:

```
bar {
    position top
    height 30

    font "monospace 11"
    tray_padding 5
    separator_symbol " | "
    workspace_min_width 30

    status_command /usr/bin/okki-status
    status_padding 0
    
    # this is up to you
    colors { ... }
```

Once done, reload sway, and the status bar should display the clock.


# Next steps

[Next: Configuration](Configuration.md)
