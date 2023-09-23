# Brightness

Provides screen brightness related information.

## Configuration

| Attribute       | Required | Type           | Default         | Description     |
|---------------- | -------- |--------------- | --------------- | --------------- |
| refresh         | no       | int            | 60000           | how often to check the brightness (in milliseconds)                |


## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | 55%                | the screen brightness percentage |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | no        |
| refresh     | yes       |


## Dependencies

| Name           | Description     |
|--------------- | --------------- |
| [brillo](https://gitlab.com/cameronnemo/brillo) | used to fetch screen brightness related information |


## Example

```yaml
modules:
  - provider:
      type: brightness
    appearance:
      format: 'Brightness: {{.Text}}'
```


## Extras


If you have key bindings in your sway configuration to change the screen brightness, you may want to force a refresh after the brightness is set.

For example the following sway bindings can do that:

```
set $refresh /usr/bin/okki-refresh

bindsym XF86MonBrightnessUp exec brightnessctl set 5%+; exec $refresh brightness
bindsym XF86MonBrightnessDown exec brightnessctl set 5%-; exec $refresh brightness
```

For more details, see the [External events](External.md) wiki page.
You can create similar hooks in any other case when you change the brightness somewhere else in the system, and you want to volume module to reflect the update immediately.
