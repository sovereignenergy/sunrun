# Temporary Sunrun mark

Fetched 14 December 2026. These files are the public logo assets used as a **temporary placeholder** on this private draft. Sunrun is a trademark of Sunrun Inc. This draft is not an official Sunrun channel. Replace this folder when the final business name is chosen. Do not redraw these files.

The path data in `wordmark.svg` is copied verbatim from the header SVG on the public Sunrun homepage. Wrapper attributes that belong to that page (CSS class, fixed width, test id) are not part of the artwork and were left off. The path and `viewBox` are unchanged.

| File | What it is | Source | Fetched |
| --- | --- | --- | --- |
| `wordmark.svg` | Sunrun wordmark, navy `#1F2647` | Inline SVG in the header of https://www.sunrun.com/ (`aria-label="sunrun logo"`, `viewBox="0 0 3573 676"`) | 2026-12-14 |
| `icon.png` | Sunrun “S” icon, 100×100 PNG | https://www.sunrun.com/sites/default/themes/sunrun/favicon.ico (the response is a PNG) | 2026-12-14 |

No separate sun-burst icon was published as its own SVG on the homepage. The favicon is the public icon, so it is the mark used for the favicon and apple touch icon.

A cream wordmark PNG is also referenced from the homepage organization schema (Frontify, title “Off White”): https://cdn-assets-us.frontify.com/s3/frontify-enterprise-files-us/eyJwYXRoIjoic3VucnVuXC9maWxlXC9yaUYzY1l0RnViMmdHWXhCMThqeS5wbmcifQ:sunrun:2xbMQhAAvTYe1dq4uoT9tdjSQMa4CFxwyhbAdfvmj6k?width=1080&format=png — not shipped here, because the SVG wordmark is the same artwork without a background.

The app reads these paths only through `src/config/brand.ts`.
