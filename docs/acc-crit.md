# Acceptance Criteria - jupyterlab_galaxalabs_titanium_dark_theme

Galaxa Labs Titanium theme for JupyterLab; palette in `style/variables.css`, overrides in `style/custom.css`.

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Application menu group dividers and the theme rule between item groups

- log: 2026-12-03T16:18:22Z @kj category created

- [ ] `ACC-MENU-1-DIVIDERS` **Menu group dividers** - MEDIUM; menu group dividers render as a subtle theme rule, not black lines
  - test: open the Settings menu, screenshot the group dividers, assert the rule colour matches the theme border colour and is not black
  - test-tags: MANUAL
  - mechanism: 2026-12-03T16:18:22Z @kj separator ::after gets border-top var(--jp-border-width) solid var(--jp-border-color2) and mix-blend-mode normal, so the rule resolves to the theme border colour instead of multiplied black
  - log: 2026-12-03T16:18:22Z @kj added
