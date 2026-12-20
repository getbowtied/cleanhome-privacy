# Clean Home presets

Design presets Clean Home can load from here, served by GitHub Pages at
https://getbowtied.github.io/cleanhome-privacy/presets/index.json

- `index.json` lists the preset files of this folder: `{ "presets": ["example.json", ...] }`.
- Each preset is one self-contained JSON file, in the same format as the presets built into the app
  (`assets/presets`): `name`, `order` and `values`, every Design Settings key it sets with its value, written as
  Advanced changes are (colors as `argb:ffrrggbb`). The app checks every key and value and ignores a preset that does
  not read.

Everything here is public as soon as it is pushed.
