# Vendored SCSS sources

Copied unmodified from the npm packages so that building the theme needs no Node.js/npm:

| Directory | Package | Version | Licence |
|-----------|---------|---------|---------|
| `bootstrap/` | [bootstrap](https://github.com/twbs/bootstrap) `scss/` | 5.3.9 | MIT (`bootstrap/LICENSE`) |
| `fontawesome/` | [@fortawesome/fontawesome-free](https://github.com/FortAwesome/Font-Awesome) `scss/` | 6.7.2 | MIT for code, see `fontawesome/LICENSE.txt` |

To update, replace the directories with the `scss/` folder of a newer release
(download the release archive from GitHub; no npm needed) and rebuild.
The matching webfonts live in `static/assets/vndr/` and `static/assets/fonts/`.
