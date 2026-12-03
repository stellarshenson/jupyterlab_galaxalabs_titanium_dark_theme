# Acceptance Criteria - jupyterlab_galaxalabs_titanium_dark_theme

Galaxa Labs Titanium theme for JupyterLab; palette in `style/variables.css`, overrides in `style/custom.css`.

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Application menu group dividers and the theme rule between item groups

- log: 2026-12-03T16:18:22Z @kj category created

- [x] `ACC-MENU-1-DIVIDERS` **Menu group dividers** - MEDIUM; menu group dividers render as a subtle theme rule, not black lines
  - evidence: screenshot /home/lab/workspace/private/jupyterlab/tmp/workflows/theme-dividers/screens/titanium-dark.png: separator sampled rgb(60, 63, 65) equals expected rgb(60, 63, 65), 9/9 separator rows match, menu background rgb(43, 43, 43)
  - test: open the Settings menu, screenshot the group dividers, assert the rule colour matches the theme border colour and is not black
  - test-tags: MANUAL
  - mechanism: 2026-12-03T16:18:22Z @kj separator ::after gets border-top var(--jp-border-width) solid var(--jp-border-color2) and mix-blend-mode normal, so the rule resolves to the theme border colour instead of multiplied black
  - log: 2026-12-03T16:18:22Z @kj added
  - log: 2026-12-03T16:40:23Z @kj closed
