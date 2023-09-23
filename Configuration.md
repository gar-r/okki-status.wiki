# Configuration

Configuring okki-status is done through a `yaml` configuration file. The file is a declarative description of your bar, in other words what modules it contains in what order, and how the modules fetch their data.

## Config file precendence

When looking for a configuration file, okki-status will check the following locations in order, and use the fist one it finds:

   1. `$XDG_CONFIG_HOME/okki-status/config.yaml`
   2. `$HOME/.config/okki-status/config.yaml`
   3. `/etc/okki-status/config.yaml`

Normally you want to add your custom configuration to either location #1 or #2.

The last entry in the list is created when installing okki-status, so it should always be available.


## Creating your custom configuration file

When setting up okki-status for the first time, you should start from the provided base configuration, which is placed under `/etc/okki-status/config.yaml`.


Make a copy of the base configuration under your home directory, this is what you should customize instead of the base configuration:

```sh
mkdir -p $HOME/.config/okki-status
cp /etc/okki-status/config.yaml $HOME/.config/okki-status/config.yaml
```


The base configuration only contains a simple clock module, but you can use it as a starting point, and as a means to check if your setup works as intended:


```yaml
modules:
  - provider:
      type: clock
```

As you can see, the configuration file describes a `bar`, which is a list of `module`s. Each module must have a `provider`.

For example to add additional modules, you would need to extend the `modules` list:

```yaml
modules:
  - provider:
      type: clock
  - provider:
      type: memory
```

## Bar

As mentioned above, a bar is just an array of modules:

| Attribute | Type  | Description |
| --------- | ----- | ----------- |
| modules   | array | the bar will render the listed modules in the specified order |

## Module

As you could see in the previous example, at a minimum modules need to have a `provider` attribute.

The following table shows all the available attributes you can configure for a module:

| Attribute    | Type              | Description                                                                                                                                                                                                           |
| ------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name        | string             | the name of the module (this can be used when referencing the module in external events). If not specified, the name will be the same as the provider type. A bar cannot contain multiple modules with the same name. |
| provider    | Provider object    | describes how the module obtains the information it displays                                                                                                                                                          |
| appearance  | Appearance object  | describes how the module looks like by default                                                                                                                                                                        |
| variants    | Variant object     | an array of appearance variations (this is one of the two ways you can conditionally set the module's  appearance based on the displayed data)                                                                        |


## Provider

Providers are responsible for obtaining the system information that the module can display. They typically either poll the system at regular intervals, and/or react to external events (something happening in the system, or mouse clicks on the module itself).

In order to make the application extensible with new providers, providers only have a single mandatory field called `type`, but they can have any number of provider-specific attributes. It's up to the provider what these attributes are, and how you need to configure them, so you should always refer to the module specific page when configuring it.

| Attribute | Type   | Description |
| --------- | ------ | ----------- |
| type      | string | tells the bar which provider to use to fetch the data |
| *         | *      | any number of extra attributes which are passed on to the provider |

### Adding multiple providers of the same type

It is possible to add multiple providers of the same type, but note that in this case you have to explicitly set the `name` attribute of the module.
For example:

```yaml
modules:
  - name: battery-1
    type: battery
    # rest of the settings
  - name: battery-2
    type: battery
    # rest of the settings
```

## Appearance

The `appearance` attribute controls how the module will look like on the bar. These attributes are closely related to the [swaybar-protocol](https://man.archlinux.org/man/swaybar-protocol.7.en).

### Format

The most important attribute is the `format` attribute, which under the hood is a [go text template](https://pkg.go.dev/text/template).
You can leverage this to create modules that display different things based on the information you get by the underlying provider. More information about this can be found in the [Tips & Tricks](Tips.md) section.

For now, it's enough to know that the default value of this attribute for every module is `{{.Text}}`, which means it directly displays the text it gets from the provider.

The following simple example shows how you can prefix the provider text with an icon:

```yaml
modules:
  - provider:
      type: clock
    appearance:
      format: '󰥔 {{ .Text }}'
```

#### Short Format

The `format_short` attribute can be used to tell swaybar how to render the module when the text needs to be shortened due to the lack of horizontal space.
On modern screens you can most likely omit this attribute altogether, but in some cases (especially when you have many modules, or when the module text is long) this can still be useful.

The following example sets different `format` and `format_short` values for a module. When there is enough horizontal space, this module will display a verbose message, otherwise it falls back to the default text.

```yaml
modules:
  - provider:
      type: memory
    appearance:
      format: 'Used: {{.Used}}, Free: {{.Free}}, Total: {{.Total}}'
      format_short: '{{.Text}}'
```

### Colors

Colors are always specified using the `#RRGGBBAA` or `#RRGGBB` HEX notation.
Use the `color` object under `appearance` to set the colors.

| Attribute     | Type   | Description |
| ---------     | ------ | ----------- |
| foreground    | string | foreground color in hex |
| background    | string | background color in hex |

For example:
```yaml
modules:
  - type: clock
    appearance:
      color:
        foreground: '#001100'
        background: '#ffd8a694'
```

The above example will create a clock module with a semi-transparent maroon background, and dark text.

### Border

It is also possible to set borders for modules with the `border` attribute.

| Attribute       | Type     | Description |
| --------------- | -------- | ----------- |
| color           | string   | the border color in hex |
| top             | int      | top border width |
| bottom          | int      | bottom border width |
| left            | int      | left border width |
| right           | int      | right border width |


Example:

```yaml
modules:
  - type: clock
    appearance:
      border:
        color: '#ffffffff'
        top: 5
        bottom: 2
        left: 10
        right: 10
```

This creates a "cutout" effect by adding a transparent white border around the module.

### Separator

Controls the separator that is rendered after the block. 
Note, that the separator character itself can be set globally in your swaybar config.

| Attribute       | Type            | Description     |
|---------------- | --------------- | --------------- |
| enabled         | boolean         | is the separator enabled |
| block_width     | int             | the block width _of the separator_ only |

The following example creates a `200` pixel width separator _after_ the memory module:

```yaml
modules:
  - provider:
      type: memory
    appearance:
      separator:
        enabled: true
        block_width: 200
  - provider:
      type: clock
```

### Other attributes

The rest of the appearance related attributes are summarized below:

| Attribute       | Type            | Description     |
|---------------- | --------------- | --------------- |
| align           | string          | controls how the text is aligned in case it does not span the full width of the block. Valid values are: left (default), right or center |
| min_width       | int             | the minimum width to use for the block |
| urgent          | boolean         | whether the block should be displayed as urgent (urgent appearance can be set in sway config) |



## Variant


# Next steps

[Next: Tips and tricks](Tips.md)
