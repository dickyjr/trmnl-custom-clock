# Custom Clock

Clock plugin using the SVG number set from `/Users/dickyjr/Documents/Clock Numbers`.

## Files

- `plugin.html`: TRMNL Platform custom/private plugin markup.
- `previews/clock-preview.html`: standalone local browser preview.
- `assets/numbers/`: copied digit SVGs, normalized to `0.svg` through `9.svg` and `colon.svg`.
- `data/sample-clock.json`: sample payload/data contract.

## Data Contract

The platform markup can use either pre-shaped clock values or the response from TimeAPI.io.

For a free live endpoint, use:

```text
https://timeapi.io/api/time/current/zone?timeZone=Africa/Nairobi
```

TimeAPI.io returns fields such as `time`, `date`, `dayOfWeek`, and `timeZone`. The template derives the clock digits from `time`.

If you use pre-shaped values, these fields are supported:

- `asset_base_url`: public base URL containing `0.svg` through `9.svg` and `colon.svg`.
- `asset_version`: optional cache-busting version appended to SVG URLs.
- `hour_tens`, `hour_ones`, `minute_tens`, `minute_ones`: string digits. These override the TimeAPI.io `time` field when present.
- `period`: optional `AM`/`PM`; use an empty string for 24-hour time.
- `time_label`: accessible full time label.
- `date_label`: date text shown below the clock.
- `timezone_label`: timezone text shown below the date.
- `updated_at`: title bar status.

## Preview

Open `previews/clock-preview.html` in a browser. It uses the copied local SVGs and simulates TRMNL X landscape and portrait views.

## Install Notes

Paste `plugin.html` into a TRMNL Platform custom/private plugin markup field.

The SVG files are hosted publicly on GitHub. Set `asset_base_url` to:

```text
https://raw.githubusercontent.com/dickyjr/trmnl-custom-clock/main/assets/numbers
```

The URL should not end in a slash. For example, `0.svg` is available at:

```text
https://raw.githubusercontent.com/dickyjr/trmnl-custom-clock/main/assets/numbers/0.svg
```

For live clock data, set the plugin strategy to polling and use the TimeAPI.io URL above. A TRMNL screen is rendered as a snapshot, so the displayed time updates only when the plugin/device refreshes.
