# Changelog

## Unreleased

## 6.0.0

- Changed: Locale now requires Laravel `^12.76`.
- Changed: Locale now requires PHP 8.4 or newer.
- Changed: Pass query parameters separately from the slug when generating a named Laravel route. A `?` inside the slug is encoded as `%3F`.
- Fixed: Route parameters with spaces or accents are no longer double-encoded when generating localized URLs.

## 4.0.0 - 2024-06-06
This release contains some breaking changes. Please go through the following changes first before upgrading:
- A minimum of php8.2 is now required.
- `thinktomorrow/url` 3.* version package is used for Root and Url logic. 
- The config file is now located at `config/locale` instead of `config/thinktomorrow/locale`.
- Default locale segment is no longer restricted to a slash '/'. The slash used to be required as default, but now if omitted, the last entry of each scope is considered the default locale instead.

### 1.3.2
- added `Locale::setAvailables()` to define available locales from a source other than config.
