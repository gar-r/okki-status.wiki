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


Make a copy of the base configuration under your home directory:

```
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

| Attribute | Type  | Description                                                   |
| --------- | ----- | ------------------------------------------------------------- |
| `modules` | array | the bar will render the listed modules in the specified order |

## Module

As you could see in the previous example, at a minimum modules need to have a `provider` attribute.

The following table shows all the available attributes you can configure for a module:

| Attribute    | Type              | Description                                                                                                                                                                                                           |
| ------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`       | string            | the name of the module (this can be used when referencing the module in external events). If not specified, the name will be the same as the provider type. A bar cannot contain multiple modules with the same name. |
| `provider`   | Provider object   | describes how the module obtains the information it displays                                                                                                                                                          |
| `appearance` | Appearance object | describes how the module looks like by default                                                                                                                                                                        |
| `variants`   | Variant object    | an array of appearance variations (this is one of the two ways you can conditionally set the module's  appearance based on the displayed data)                                                                        |


## Provider

## Appearance

## Variants


# Next steps

[Next: Tips and tricks](Tips.md)