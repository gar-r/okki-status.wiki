# Provider name

A simple update indicator.

## Configuration

| Attribute       | Required | Type           | Default         | Description     |
|---------------- | -------- |--------------- | --------------- | --------------- |
| check_command   | yes      | string         | -               | command used to check if there are any updates |
| check_command_args | no    | string array   | -               | arguments to supply to the check command |
| update_command  | no       | string         | -               | command used to execute an update |
| update_command_args | no   | string array   | -               | arguments to supply to the update command |
| refresh_minutes | no       | int            | 60              | how often to check for updates in minutes |
| ignore_exit_error | no     | boolean        | false           | if the check command returns with a non 0 error code, do not treat it as an error |

Some important notes regarding the commands:
   * the commands should not contain arguments, only the executable name, arguments should be only provided in the respective `_args` array, exactly one argument per item
   * the check command __must__ return one update per line (lines can contain the name and version, or any other information)
   * the update command is executed, when the module is clicked
   * it is recommended to spawn the update command in a terminal emulator (especially if it has an interactive element, for example a password prompt)


## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | 165                | the number of updates available |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | yes       |
| refresh     | yes       |



## Dependencies

| Name           | Description     |
|--------------- | --------------- |
|                |                 |


## Example

The following example creates an Arch Linux update indicator:

```yaml
modules:
  - provider:
      type: updates
      refresh_minutes: 15
      check_command: '/usr/bin/checkupdates' # requires pacman-contrib
      ignore_exit_error: true
      update_command: '/usr/bin/kitty'
      update_command_args: [ "--hold", "sh", "-c", "/usr/bin/yay", "-Syu" ]
    appearance:
      format: '󰣇  {{ .Text }}'
```
