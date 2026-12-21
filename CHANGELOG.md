# Changelog

## 5.5.0 - 2026-12-21

### Changed

- Requires `innmind/static-analysis:~2.1`

## 5.4.0 - 2026-08-01

### Added

- `Innmind\Url\Path::file()` to create file paths that can contain otherwise invalid characters `?` and `#`

## 5.3.2 - 2026-06-21

### Fixed

- Scenario that lead to an empty path generation

## 5.3.1 - 2026-06-21

### Added

- `Innmind\Url\Scheme::less()`

### Changed

- _Scheme less_ urls now keep their leading `//` when converted to strings

### Fixed

- Url parsing idempotency with partially encoded characters
- `Query::of()` silently lost characters
- `Path::of()` silently lost characters
- `Host::of()` silently lost characters
- `Password::of()` silently lost characters
- `User::of()` silently lost characters
- `Scheme::of()` silently lost characters

## 5.3.0 - 2026-05-14

### Changed

- Requires `innmind/black-box:~7.0`

## 5.2.1 - 2026-04-09

### Fixed

- Some relative paths were parsed as absolute ones
- Resolving a relative path from a root path returned an invalid path (as it started with 2 `/`)

## 5.2.0 - 2026-03-17

### Added

- `Innmind\Url\Url::resolve()`

### Fixed

- Urls made only of relative paths were improperly parsed

## 5.1.0 - 2026-01-24

### Changed

- Require PHP `8.5`
- User, password, query and fragment values are not url encoded (allowing for previously invalid values)

## 5.0.0 - 2026-01-18

### Added

- `Innmind\Url\Url::attempt()`

### Changed

- Require PHP `8.4`
- `Innmind\Url\Url` constructor is now private, use `::from()` instead
- Passwords are now longer included in error messages

### Removed

- `Innmind\Url\Exception\Exception`
- `Innmind\Url\Exception\DomainException`
- `Innmind\Url\Exception\PasswordCannotBeSpecifiedWithoutAUser`

## 4.4.0 - 2025-03-20

### Added

- Support for `innmind/black-box` `6`

## 4.3.2 - 2024-10-26

### Fixed

- The password was still being visible inside the `Innmind\Url\Authority\UserInformation::$string` property. The property has been removed.

## 4.3.1 - 2024-10-19

### Changed

- `Innmind\Url\Authority\UserInformation\Password` inner value is now stored inside a `\SensitiveParameterValue` to prevent a password being accidently displayed in a dump/log.

## 4.3.0 - 2023-09-16

### Added

- Support for `innmind/immutable` `5`

## 4.2.0 - 2023-07-08

### Changed

- Require `innmind/black-box` `5`

### Removed

- Support for PHP `8.0` and `8.1`

## 4.1.0 - 2022-01-23

### Changed

- Bump minimum version of [`league/uri-components`](https://packagist.org/packages/league/uri-components) to `~2.0`
