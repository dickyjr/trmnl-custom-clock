# Custom Clock

Clock plugin using the SVG number set from `/Users/dickyjr/Documents/Clock Numbers`.

## Files

- `plugin.html`: TRMNL Platform custom/private plugin markup.
- `previews/clock-preview.html`: standalone local browser preview.
- `assets/numbers/`: copied digit SVGs, normalized to `0.svg` through `9.svg` and `colon.svg`.
- `data/sample-clock.json`: sample payload/data contract.

## Data Contract

The platform markup expects pre-shaped clock values:

- `asset_base_url`: public base URL containing `0.svg` through `9.svg` and `colon.svg`.
- `asset_version`: optional cache-busting version appended to SVG URLs.
- `hour_tens`, `hour_ones`, `minute_tens`, `minute_ones`: string digits.
- `period`: optional `AM`/`PM`; use an empty string for 24-hour time.
- `time_label`: accessible full time label.
- `date_label`: date text shown below the clock.
- `timezone_label`: timezone text shown below the date.
- `updated_at`: title bar status.

## Preview

Open `previews/clock-preview.html` in a browser. It uses the copied local SVGs and simulates TRMNL X landscape and portrait views.

## Install Notes

Paste `plugin.html` into a TRMNL Platform custom/private plugin markup field.

Host the SVG files somewhere public and set `asset_base_url` to that folder URL. The URL should not end in a slash. For example, if `0.svg` is available at:

```text
https://example.com/clock-numbers/0.svg
```

then `asset_base_url` should be:

```text
https://example.com/clock-numbers
```

For the live clock data, use a polling endpoint, webhook, or server-side transform that returns the fields listed above. A TRMNL screen is rendered as a snapshot, so the displayed time updates only when the plugin/device refreshes.
