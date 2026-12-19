
# Change Log
All notable changes to this project will be documented in this file.

## [2.1.0] - 2026-12-19

### Added
- AdonisJS 7 support (`@adonisjs/core` peer dependency is now `^6.17.0 || ^7.0.0`)

## [2.0.7] - 2025-08-05
 
### Added
- Introduced updated method interfaces to align with new AdonisJS best practices (existing methods remain available for backward compatibility)
- Code refactored
- paginate() will now throw an error if called with anything other than an array of objects

## [2.0.5] - 2025-07-19
 
### Added
- Added support for [MongoDB ODM for AdonisJS](https://github.com/DreamsHive/adonis-odm)

## [2.0.0] - 2024-06-19
 
### Added
- pick() for picking certain values only
- omit() for excluding certain values from results
- redefine() for composing results according to manually defined map
- paginate() and refinePaginate() for offset-based paginating of the results
- Method chaining support

## [1.1.0] - 2024-04-03
 
### Added
- Offset-based pagination support

## [1.0.3] - 2024-02-21
  
First release.
