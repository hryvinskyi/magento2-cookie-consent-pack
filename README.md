# Cookie Consent for Magento 2

Metapackage that installs the cookie consent module with its three vendor adapters: banner and preferences, a cookie declaration, script and embed gates, cookie guards, consent records and a setup wizard, with Google consent mode, the Meta pixel, and Microsoft UET and Clarity.

```bash
composer require hryvinskyi/magento2-cookie-consent-pack
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

It installs:

- `hryvinskyi/magento2-cookie-consent`, the consent module;
- `hryvinskyi/magento2-cookie-consent-google`, Google consent mode;
- `hryvinskyi/magento2-cookie-consent-meta`, the Meta pixel;
- `hryvinskyi/magento2-cookie-consent-microsoft`, Microsoft UET and Clarity.

Two optional bridges are suggested, never required:

- `hryvinskyi/magento2-cookie-consent-llm` suggests a category, a provider and a purpose for storage names seen on the storefront, and writes and translates texts in the admin, through `hryvinskyi/magento2-llm` and one of its provider modules;
- `hryvinskyi/magento2-cookie-consent-data-layer` shows the Google tags the GA4 data layer loads as managed by it in the consent admin, for a store that runs `hryvinskyi/magento2-data-layer`.

Start with **Stores › Cookie Consent › Setup**. Each module's README describes its settings, pages and limits.
