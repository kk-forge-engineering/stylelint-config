# Changelog

## [Unreleased]

### Fixed

- The `tokens` preset accepts whitespace inside `var()` references and their token fallbacks in `font-weight` and `line-height`.
- The `tokens` preset catches mixed-case spellings of `prefers-color-scheme`, `width`, `min-width`, and `max-width` in `@media` and `@custom-media` queries.
- The `tokens` preset reports `device-cmyk()` outside `tokens.css`.
