# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.0] - 2026-12-14

### Changed
- `hryvinskyi/magento2-cookie-consent` `1.5.*`: under the opt-in model a store can select categories, such as
  statistics, that run for a visitor who has not chosen yet (**On Before a Choice**); "Reject all", a choice without
  them and a respected privacy signal turn them off. 1.4 is included: the consent records and the endpoint limits use
  the visitor address the store trusts, which requires `hryvinskyi/magento2-client-address` `^1.1`. The adapters stay
  at `1.0.*`.

## [1.3.0] - 2026-12-02

### Changed
- `hryvinskyi/magento2-cookie-consent` `1.3.*`: the banner takes a background, a text colour and a button text colour of the store's own, with a colour picker on the configuration page and in the setup wizard, and shows a warning where a colour would be hard to read. The adapters stay at `1.0.*`.

## [1.2.0] - 2026-12-01

### Changed
- `hryvinskyi/magento2-cookie-consent` `1.2.*`: the consent script is a static file of the theme, built by static content deployment and served by the web server or a CDN without booting Magento. After the upgrade run `setup:upgrade`, `setup:di:compile` and `setup:static-content:deploy`, then clean the cache, the page cache included. The adapters stay at `1.0.*`.

## [1.1.0] - 2026-12-01

### Changed
- `hryvinskyi/magento2-cookie-consent` `1.1.*`: the cookies the store sets itself are listed under the store's name. The adapters stay at `1.0.*`.

## [1.0.0] - 2026-11-30

### Added
- The pack: `hryvinskyi/magento2-cookie-consent` with its Google, Meta and Microsoft adapters, `1.0.*` each; the language-model and GA4 data-layer bridges suggested.
