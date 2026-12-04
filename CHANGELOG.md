# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
### Deprecated
### Changed
### Fixed
### Security


## [v6.1.1](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v6.1.1) - 2026-12-04
### Fixed
- fixed the Symfony 8.2 deprecation about adding listeners at runtime to the compiled `event_dispatcher`: on Symfony 8.2+ the Solarium clients now use a new `nelmio_solarium.event_dispatcher` service, a `ScopedEventDispatcher` wrapping `event_dispatcher` (#143)

## [v6.1.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v6.1.0) - 2026-08-21
### Added
- support for Solarium 7 (#142)

## [v6.0.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v6.0.0) - 2025-12-16
### Added
- strict types declaration to all PHP files (add missing types, declare strict types and some improvements #140)
- return types to Nelmio\SolariumBundle\ClientRegistry and Nelmio\SolariumBundle\DependencyInjection\Configuration (add missing types, declare strict types and some improvements #140)
- support for Symfony 8 (#139)
### Changed
- marked classes as final: Nelmio\SolariumBundle\DependencyInjection\Configuration, Nelmio\SolariumBundle\DependencyInjection\NelmioSolariumExtension, Nelmio\SolariumBundle\Logger (add missing types, declare strict types and some improvements #140)
- removed support for PHP 8.1 (#140)

## [v5.2.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.2.0) - 2025-10-19
### Changed
- moved the service configuration from XML to PHP format; this avoids deprecation notices on Symfony 7.4 and is required for Symfony 8 compatibility (#137)
- removed support for PHP < 8.1 (#136)
- removed support for Solarium < 6.4.1 (#136)
- removed support for Symfony 5.4, 6.2, 6.3, 7.0, 7.1 and 7.2 (#136)

## [v5.1.1](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.1.1) - 2025-02-25
### Fixed
- fixed the Symfony 7.1 deprecation notice by extending `Symfony\Component\DependencyInjection\Extension\Extension` instead of the internal `Symfony\Component\HttpKernel\DependencyInjection\Extension` (#132)

## [v5.1.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.1.0) - 2023-11-29
### Added
- support for Symfony 7 (#130)
- documentation for the load balancer plugin (#129)

## [v5.0.2](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.0.2) - 2023-06-06
### Fixed
- fixed deprecations about missing return types for `NelmioSolariumExtension::load()` and `Logger::collect()` (#128)

## [v5.0.1](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.0.1) - 2023-04-20
### Changed
- removed support for Symfony 4.4, 5.3, 6.0 and 6.1 (#123, #125)
- removed support for Solarium < 6.2 (#125)

## [v5.0.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v5.0.0) - 2021-11-16
### Added
- Added compatibility with Solarium ^6.1
- Added support for PHP 8
- Added support for Symfony 6
### Changed
- Dropped support for Solarium 5
- Dropped support for PHP 7.2
- Removed the deprecated `adapter_class` configuration option
- Removed the deprecated `timeout` configuration option

## [v4.1.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v4.1.0) - 2021-11-15
### Added
- Added `adapter_service` and `adapter_timeout` configuration options
### Deprecated
- Deprecated the `adapter_class` configuration option. Use `adapter_service` instead for custom adapters.
- Deprecated the `timeout` option for endpoints. Configure the timeout on the client using `adapter_timeout` or configure your custom adapter service accordingly.
### Changed
- Removed support for Symfony <= 4.4, 5.0, 5.1 and 5.2
- Require Solarium ^5.2
### Fixed
- Fixed deprecations introduced in Solarium 5.2

## [v4.0.0](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v4.0.0) - 2020-05-08
### Changed
 - Add support for Symfony v5.x [#PR-98](https://github.com/nelmio/NelmioSolariumBundle/pull/98)

## [v4.0.0-rc.1](https://github.com/nelmio/NelmioSolariumBundle/releases/tag/v4.0.0-rc.1) - 2019-12-16
### Changed
 - Removed support for PHP 7.1 (require PHP >= 7.2)
 - Removed support for unmaintained Symfony versions
 - Require Solarium >= 5.x
### Fixed
- Fixed Symfony 4.4 deprecations
