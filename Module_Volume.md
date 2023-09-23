# Volume

Provides volume related information.

## Configuration

| Attribute       | Required | Type           | Default         | Description     |
|---------------- | -------- |--------------- | --------------- | --------------- |
| refresh         | no       | int            | 60000           | how often to check the volume (in milliseconds)                |
| show_mic        | no       | boolean        | false           | also display input (mic) volume |


Note: this provider will always query the _default_ sinks and sources.


## Values supplied to format templates

| Value          | Example            | Description     |
|--------------- | ------------------ | --------------- |
| Text           | (M)30%, (M)100%    | see below       |
| SinkVolume     | 89                 | the current volume of the default sink |
| SinkMuted      | true               | is the default sink muted |
| SourceVolume   | 89                 | the current volume of the default source |
| SourceMuted    | true               | is the default source muted |


The default format text is assembled as follows:

  * each volume is displayed as percentage (for example: `30%`)
  * when the channel is muted, a `(M)` string is prefixed (for example: `(M)30%`)
  * when `show_mic` is `false`, or the source value is otherwise missing, only the sink string will be displayed
  * otherwise the sink and source strings are joined by a `, ` (single comma and space)


## Events

The provider can react to mouse click events:

| Mouse button   | Action          |
|--------------- | --------------- |
| left   | toggles mute on the default sink |
| right  | toggles mute on the default source |



## Dependencies

| Name           | Description     |
|--------------- | --------------- |
| wpctl          | wireplumber is required |

## Extras

If you have media key bindings set up in your sway configuration, you may want to force a refresh of the module after one of the respective multimedia buttons are pressed.

For example the following sway bindings to exactly that:

```
set $refresh /usr/bin/okki-refresh

bindsym XF86AudioMute exec wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle; exec $refresh volume
bindsym XF86AudioRaiseVolume exec wpctl set-volume -l 1.5 @DEFAULT_AUDIO_SINK@ 5%+; exec $refresh volume
bindsym Shift+XF86AudioRaiseVolume exec wpctl set-volume -l 1.5 @DEFAULT_AUDIO_SINK@ 1%+; exec $refresh volume
bindsym XF86AudioLowerVolume exec wpctl set-volume -l 1.5 @DEFAULT_AUDIO_SINK@ 5%-; exec $refresh volume
bindsym Shift+XF86AudioLowerVolume exec wpctl set-volume -l 1.5 @DEFAULT_AUDIO_SINK@ 1%-; exec $refresh volume

```

For more details, see the [External events](External.md) wiki page.
You can create similar hooks in any other case when you change the volume somewhere else in the system, and you want to volume module to reflect the update immediately.
