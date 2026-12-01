# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-01
### Changed
- Adapted scraping selectors and URL parameters (`type=episode`, `network=`) to TVer's December 2026 DOM and routing updates.
- Swapped `Title` and `SubTitle` selectors and switched to partial-match CSS selectors to tolerate CSS Modules hash updates.
- Improved episode coverage under infinite-scroll pagination by querying multiple sort orders (`newest`, `ending_soon`, `popularity`).

## [0.3.0] - 2026-11-24
### Changed
- Replaced the `chrono` crate with `jiff` for date and time handling.

## [0.2.0] - 2026-07-09
### Added
- Muted the stdout and stderr logs of chromedriver process during startup.

## [0.1.0] - 2026-06-25
### Added
- New Release.
  A lightweight, keyboard-driven TVer drama aggregator and streaming CLI utility.
