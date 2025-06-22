# Tips & Tricks

This page contains useful, real-life examples using the built-in modules.


## Battery icon

This example demonstrates how to set up a battery module, that has a dynamically changing icon based on the battery state (charging, discharging) and battery level.

```yaml
modules:
  - provider:
      type: battery
      device: battery_BAT0
    variants:
      # any%, charging
      - template: '{{.State}}'
        pattern: '^1&'
        appearance:
          format: '󰚥 {{ .Percentage }}%'
      # above 90%
      - pattern: '^(1\d\d|9\d)%$'
        appearance:
          format: '󰁹 {{ .Percentage }}%'
      # 60%..89%
      - pattern: '^[6,7,8]\d%$'
        appearance:
          format: '󰂀 {{ .Percentage }}%'
      # 30%..59%
      - pattern: '^[3,4,5]\d%$'
        appearance:
          format: '󰁾 {{ .Percentage }}%'
      # 10%..29%
      - pattern: '^[1,2]\d%$'
        appearance:
          format: '󰁼 {{ .Percentage }}%'
      # 0%..9%
      - pattern: '^\d%$'
        appearance:
          format: '󰁺 {{ .Percentage }}%'
          urgent: true
```

Explanation:

The module uses variants to control the dynamic icon. The first variant is templated, uses the `{{.State}}` variable to detect when the battery is charging by matching it against the value `1`. The rest of the variants just match different levels of percentage intervals (they use the default value for template, which is `{{.Text}}` as mentioned earlier). The last variant also adds the `urgent` appearance, when the percentage is in the single digits.


## Wireless signal strength as icon

This example configures a wireless module to show a dynamically changing icon based on the signal strength.

```yaml
modules:
  - provider:
      type: wireless
      interface_name: wlan0
    appearance:
      format: '
        {{if eq .Text "?"}}󰤫
        {{else}}
          {{if ge .SignalStrength -25 }}󰤨
          {{else if ge .SignalStrength -50 }}󰤥
          {{else if ge .SignalStrength -75 }}󰤢
          {{else}}󰤟
          {{end}} {{ .SSID }}
        {{end}}'

```

Explanation:

While we could easily use variants in a similar way to the battery example, in this case we only want to change the text format, and not interested in changing any additional appearance attributes based on the module text.

This means we can set up a  simple go text template expression as the module `format`, which uses the `SignalStrength` attribute of the provider to determine the icon. We also use the `Text` attribute to determine if the Wifi is connected at all, and the `SSID` attribute to display it's SSID name.


## Hide volume percentage when muted

This example adds a volume module, where the Sink (output) and Source (mic) volumes are shown separately, and if either of them are muted, only the muted icon is displayed.

```yaml
modules:
  - provider:
      type: volume
      show_mic: true
    appearance:
      format: '
        {{if .SinkMuted }}󰝟 {{else}}󰖀 {{ .SinkVolume }}%{{end}}
        {{ " " }}
        {{if .SourceMuted}}󰍭 {{else}}󰍬 {{ .SourceVolume }}%{{end}}'

```

Explanation:

This is again a good use case for `format` templates, since we want to add some logic based on various provider attributes (`SinkMuted`, `SinkVolume`, `SourceMuted`, `SourceVolume`).
We add two distinct `if` conditions to the template to handle the four possible cases. Note, that the template by default does not preserve white space, so we needed to add a `{{ " " }}` expression to add a small gap between the volume and mic formats.


## Clock that toggles between time and date on click

```yaml
modules:
  - provider:
      type: clock
      clock_format: "15:04"
      clock_format_alternate: "2006-01-02"
    appearance:
      format: '󰥔 {{ .Text }}'
    variants:
      - pattern: '^\d{4}-\d{2}-\d{2}$'
        appearance:
          format: '󰃭 {{ .Text }}'

```

Explanation:

Note, that handling mouse click events is the responsibility of the provider. The `clock` module by default can react to mouse click events, and toggle its state between _standard_ and _alternate_ modes. These are in turn configured by the `clock_format` and `clock_format_alternate` provider attributes.

The only remaining thing to do is to add a variant to change the icon to a calendar icon instead of the default clock icon when the displayed text matches the date pattern.
