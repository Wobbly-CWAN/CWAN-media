# CWAN-media

Icons and screenshots for the mods in the [Wobbly-CWAN](https://github.com/Wobbly-CWAN) catalog. CWAN, the mod manager, shows them in its mod list and mod details. They're served from GitHub Pages:

https://wobbly-cwan.github.io/CWAN-media/index.json

A bot writes everything here: the "Publish mod images" workflow in [CWAN-NetKAN](https://github.com/Wobbly-CWAN/CWAN-NetKAN). Hand edits get overwritten. To add or change a mod's images, see the "Images" section of the CWAN-NetKAN README.

## Layout

- `index.json` maps each mod identifier to its images. Paths are relative to the file:

  ```json
  {"spec": 1,
   "mods": {"SomeMod": {"icon": "SomeMod/icon-0123456789ab.png",
                        "screenshots": ["SomeMod/89abcdef0123.jpg"]}}}
  ```

- `<Identifier>/icon-<hash>.png` is a 128×128 PNG icon.
- `<Identifier>/<hash>.jpg` is a screenshot, at most 1280×720.

A file's name comes from a hash of its source image, so a file never changes once it's published. Old files stay, because older copies of `index.json` may still point at them.

## Licence

There's no single licence for this repository. See [NOTICE](NOTICE).
