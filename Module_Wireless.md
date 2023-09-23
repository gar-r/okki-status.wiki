# Provider name

A provider that supplies information about the Wi-fi connection.

## Configuration

| Attribute       | Required | Type           | Default         | Description     |
|---------------- | -------- |--------------- | --------------- | --------------- |
| interface_name  | yes      | string         |                 | the wireless interface name |
| refresh         | no       | int            | 5000            | the refresh interval in milliseconds |


The interface name should be set according to the output of the `iw dev` command.
For example:

```sh
$ iw dev | grep Interface

        Interface wlan0
```


## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | My-Wifi (-65dBm)   | the wireless SSID and signal strength in brackets |
| SSID           | My-Wifi            | the wireless SSID name |
| SignalStrength | -65                | the wireless signal strength in dBm |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | no        |
| refresh     | yes       |



## Dependencies

| Name           | Description     |
|--------------- | --------------- |
|                |                 |


## Example

```yaml
modules:
  - provider:
      type: wireless
      interface_name: wlan0
```

