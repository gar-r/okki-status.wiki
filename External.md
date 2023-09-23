# External events

## How to refresh a module?

Use the built-in `okki-refresh` script, which is installed under `/usr/bin/okki-refresh`.
The script accepts a single parameter, the module name.

Remember, that the module name is either declared by you in the configuration file. If you did not specify a name for the module, the name will implicitly be the module's provider `type`.

Example:

```sh
$ /usr/bin/okki-refresh updates
```

The above command refreshes the updates module.


## Under the hood

okki-status can receive events via a dbus session interface:

|                       | Value              |
|-----------------------| ------------------ |
| dbus interface name   | hu.okki.garric.OkkiStatus   |
| dbus object name      | /hu/okki/garric/OkkiStatus  |
| method name           | Refresh                     |
| parameter             | direction=in, type=s        |


The `okki-refresh` utility is just a simple shell script that invokes the `dbus-send` command for you with the appropriate parameters.
