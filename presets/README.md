# Clean Home presets

Design presets Clean Home can load from here, served by GitHub Pages at
https://getbowtied.github.io/cleanhome-privacy/presets/index.json

- `index.json` lists the preset files of this folder: `{ "presets": ["example.json", ...] }`.
- Each preset is one JSON file in the same format as the presets built into the app (`assets/presets`):
  `name`, `order`, an optional `palette` (a generated palette's name) and optional `values` (Design Settings keys to
  values, written as Advanced changes are). The app checks every key and value and ignores a preset that does not read.

Everything here is public as soon as it is pushed.
