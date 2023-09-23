# Battery 

Provides battery specific information for a user defined battery device.

## Configuration

| Attribute       | Required | Type            | Default         | Description     |
|---------------- | -------- | --------------- | --------------- | --------------- |
| device          | yes      | string          | -               | the name of the battery device                |


The name of the installed battery devices can be found out using the dbus UPower interface.
For example:

```sh
$ dbus-send --print-reply \
            --system \
            --dest=org.freedesktop.UPower \
            /org/freedesktop/UPower \
            org.freedesktop.UPower.EnumerateDevices

method return sender=:1.386 -> dest=:1.451 reply_serial=2
   array [
      object path "/org/freedesktop/UPower/devices/line_power_AC"
      object path "/org/freedesktop/UPower/devices/battery_BAT0"
   ]
```

In the above example the battery device name would be `battery_BAT0`.



## Values supplied to format templates

| Value          | Example    | Description     |
|--------------- | ---------- | --------------- |
| Text           | \[+\]58%   | the current capacity percent, prefixed with `[+]` if the device is charging |
| TimeToEmpty    | 123        | the time till the device is empty in seconds (only when discharging) |
| TimeToFull     | 123        | the time till the device is full in seconds (only when charging)  |
| Percentage     | 58.2334    | the capacity percent represented as a floating point number |
| State          | 0          | the device state (see below) |


Device state can assume the following values:

| Value | Description        |
| ----- | ------------------ |
| 0     | Unknown            |
| 1     | Charging           |
| 2     | Discharging        |
| 3     | Empty              |
| 4     | Fully charged      |
| 5     | Pending charge     |
| 6     | Pending discharge  |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | no        |
| refresh     | no        |


## Dependencies

| Name           | Description     |
|--------------- | --------------- |
| dbus           | the module receives updates via dbus |
| upower         | the module uses the UPower dbus interface to query the battery info |


## Example

```yaml
modules:
  - provider:
      type: battery
      device: battery_BAT0
    appearance:
      format: '{{ .Text }}'
    variants:
      - pattern: '^\d%$' # critically low
        appearance:
          urgent: true
```
