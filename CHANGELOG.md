# Changelog

<!-- <START NEW CHANGELOG ENTRY> -->

## [1.0.69] - 2026-12-23

### Changed

- Upgrade to extension template v4.7.0 and Makefile 1.50

### Fixed

- A terminal in JupyterLab 4.7 shows one scrollbar, the browser's, in place of two side by side: the theme hides the second scrollbar, which the terminal component xterm.js draws itself

## [1.0.67] - 2026-12-03

### Fixed

- Menu group dividers draw the reference divider's colour, the 1px rgb(60, 63, 65) theme border rule, with normal blending, in place of the near-black line that JupyterLab's core `mix-blend-mode: multiply` rule produced

## [1.0.66] - 2026-11-03

### Fixed

- A docked panel shows one line between its title band and its first section band, in place of two: `--jp-border-color2` follows the panel background `--jp-layout-color2`, so every `--jp-border-color2` line of the theme is #3c3f41 in place of #424242

## [1.0.64] - 2026-10-31

### Changed

- Require Python 3.12

## [1.0.63] - 2026-10-31

### Changed

- Apply the template files and packages the upgrade left out

### Fixed

- Keep the package-lock.json indent stable between tools

## [1.0.61] - 2026-10-30

### Changed

- Upgrade to extension template v4.6.5 and Makefile 1.46

### Fixed

- Take the scoped @stellarshenson/galaxalabs-jupyterlab-titanium-dark-theme npm name

<!-- <END NEW CHANGELOG ENTRY> -->

## [1.0.59] - 2026-10-14

### Fixed

- The file browser row under a dragged file is readable: white text and icons on the darker brand blue with a dashed outline, in place of grey text on pale blue (1.75:1 → 4.6:1)
- The drag image of a file uses the sidebar colour with the main text colour and an accent border, in place of a half-transparent fill under grey text

## [1.0.56] - 2026-10-07

### Changed

- Scrollbars are thin. Every scrolling area in JupyterLab now draws the narrow scrollbar that the MOTD tab of `jupyterlab_galaxahub_motd_extension` uses: 10px wide in Chrome, where it was 15px. The thumb and track colours are unchanged

## [1.0.54] - 2026-09-07

### Changed

- No functional change. Released alongside the light siblings so all four Galaxa themes carry a release from the same date. The colourful-tab dark palette is unchanged in this round and the theme never overrode it

## [1.0.53] - 2026-09-07

### Changed

- No functional change. Released alongside the light siblings so all four Galaxa themes carry a release from the same date. Colourful-tab accents verified on screen and by computed style to render identically to stock JupyterLab Dark - the tab bar sits within 3 CIELAB L\* of stock's, so no palette override is needed here

## [1.0.52] - 2026-09-06

### Changed

- Theme menu entry renamed to `Galaxa Dark Theme - Titanium`
- Renamed into the galaxalabs family: the GitHub repository is now `jupyterlab_galaxalabs_titanium_dark_theme` and the npm and PyPI distributions are `galaxalabs_jupyterlab_titanium_dark_theme`. The previous distribution `stellars_jupyterlab_darcula_theme` is frozen at 1.0.51 and receives no further releases; installations of it must be replaced rather than upgraded

## [1.0.51] - 2026-09-05

### Changed

- Theme menu entry renamed to `Galaxa Dark Theme - Concrete`, which groups the four sibling themes into one contiguous block in the theme picker. Only the display name registered with `IThemeManager` changes - the repository, the npm package and the PyPI distribution keep their identifiers, so existing installations keep working

## [1.0.50] - 2026-09-05

### Changed

- Theme menu entry renamed to `Concrete Dark Theme`. Only the display name registered with `IThemeManager` changes - the repository, the npm package and the PyPI distribution keep their identifiers, so existing installations keep working

## [1.0.49] - 2026-07-02

### Fixed

- Suppressed the stuck pressed-state box-shadow on file browser toolbar buttons - JupyterLab leaves the Upload button at `aria-pressed="true"` after a file upload, which rendered a permanent inset shadow

### Changed

- Updated build `Makefile` to canonical v1.32 - build now uses a project-local `.nodeenv/` instead of overwriting the Python prefix
- Added `.nodeenv/` to `.gitignore`
