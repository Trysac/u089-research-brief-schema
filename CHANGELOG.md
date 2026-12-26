# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Datetimes with hour 24 are rejected on every Python version; Python 3.14 accepted them.

### Added

- Added typed research brief and topics contracts with a dependency-free validator (complete capped error lists, cross-field rules, RFC 3339 datetimes), to_dict serialisation and JSON Schema 2020-12 export.
- Initial project structure from the factory utility template.
