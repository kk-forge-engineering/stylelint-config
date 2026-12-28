# Changelog

## [Unreleased]

### Fixed

- The `tokens` preset accepts whitespace inside `var()` references and their token fallbacks in `font-weight` and `line-height`.
- The `tokens` preset catches mixed-case spellings of `prefers-color-scheme`, `width`, `min-width`, and `max-width` in `@media` and `@custom-media` queries.
- The `tokens` preset reports `device-cmyk()` outside `tokens.css`.

## [1.1.0] - 2026-11-15

### Added

- The `tokens` preset checks that style values come from design tokens.

[Unreleased]: https://github.com/kk-forge-engineering/stylelint-config/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/kk-forge-engineering/stylelint-config/compare/v1.0.1...v1.1.0
