# Clock

The clock module can display the current date & time, rendered with a user defined format.

## Configuration

| Attribute               | Required | Type            | Default             | Description     |
|----------------         | -------- | --------------- | ---------------     | --------------- |
| clock_format            | no       | string          | 2006-01-02 15:04:05 | normal time format     |
| clock_format_short      | no       | string          | 15:04               | short form time format |
| clock_format_alternate  | no       | string          | 15:04               | alternate time format  |

Note: [check this page](https://pkg.go.dev/time#pkg-constants) to find out what layout strings can be used for the date&time format.



## Values supplied to format templates

| Value          | Description     |
|--------------- | --------------- |
| Text           | same as Full    |
| Full           | contains the current time formatted with `clock_format` in normal mode, or `clock_format_alternate` in alternate display mode (when clicked) |
| Short          | contains the current time formatted with `clock_format_short` |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | yes       |
| refresh     | no        |



## Dependencies

This provider has no dependencies.


## Example

```yaml
modules:
  - provider:
      type: clock
      clock_format: "2006-01-02 15:04"
      clock_format_short: "15:04"
    appearance:
      format: '{{ .Text }}'
      format_short: '{{ .Short }}'
```
