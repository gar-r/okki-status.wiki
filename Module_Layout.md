# Provider name

The layout provider displays the active keyboard layout.

## Configuration

| Attribute           | Required | Type           | Default         | Description     |
|-------------------- | -------- |--------------- | --------------- | --------------- |
| keyboard_identifier | yes      | string         | -               | the sway keyboard identifier (see below) |
| shorten             | no       | boolean        | false           | shorten the layout name (i.e. "en" instead of "English (US)") |


It is important that you set the keyboard identifier to the correct value.
You obtain the keyboard identifier by running the following command:

```sh
swaymsg -t get_inputs
```

```
Input device: Asus Keyboard
  Type: Keyboard
  Identifier: 2821:6582:Asus_Keyboard
  Product ID: 6582
  Vendor ID: 2821
  Active Keyboard Layout: English (US)
  Libinput Send Events: enabled

Input device: Sleep Button
  Type: Keyboard
  Identifier: 0:3:Sleep_Button
  Product ID: 3
  Vendor ID: 0
  Active Keyboard Layout: English (US)
  Libinput Send Events: enabled

...
```

Observe the output, and identify the appropriate device.
Use the exact value of the `Identifier` field. In the above example, if I want to configure the "Asus Keyboard" device, this would be: `2821:6582:Asus_Keyboard`


## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | English (US)       | the layout as appears in sway input device list, or the first 2 characters if `shorten` is enabled |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | yes       |
| refresh     | no        |

This provider does not react to refresh events, because it subscribes to sway's input change event, and gets a notification as soon as a change happens. 



## Dependencies

| Name           | Description     |
|--------------- | --------------- |
|                |                 |


## Example


```yaml
modules:
  - provider:
      type: layout
      keyboard_identifier: '2821:6582:Asus_Keyboard'
      shorten: true
```
