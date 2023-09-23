# Provider name

Provides system RAM information.

## Configuration

| Attribute       | Required | Type           | Default         | Description     |
|---------------- | -------- |--------------- | --------------- | --------------- |
| refresh         | no       | int            | 5000            | the refresh interval in milliseconds |



## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | 25%                | used memory percentage (used/total)*100 |
| Free           | 1925000            | free memory in bytes |
| Used           | 1925000            | used memory in bytes |
| Total          | 1925000            | total memory in bytes |


## Events

| Event       | Handled?  |
| ----------- | --------- |
| click       | no        |
| refresh     | no        |



## Dependencies

| Name           | Description     |
|--------------- | --------------- |
|                |                 |


## Example

```yaml
modules:
  - provider:
      type: memory
    variants:
      - pattern: '^(1\d\d|9\d)%$' # above 90%
        appearance:
          urgent: true
```
