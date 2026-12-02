## About Me

I'm **Hossein**, a backend engineer who likes a problem once it stops being a one-line fix. Most of that work is PHP and Laravel.

I have built:

* **Trusted proxies that stay current** ([Laravel Edge Trust](https://github.com/hosni/laravel-edge-trust) - keeps `TrustProxies` aligned with Cloudflare, CloudFront, Fastly, and other edge ranges, refreshed off the request path - **PHP**)
* **A Carbon that knows more calendars** ([Boron](https://github.com/hosni/boron) - Jalali, Hijri, and Gregorian drop-in for Carbon, including Laravel date casts - **PHP**)
* **A look at PHP after the compiler** ([Rephper](https://github.com/hosni/rephper) - Zend extension that reads op arrays, then rebuilds control flow, loops, `match`, `try` / `catch`, and PHP again - **C / PHP**)
* **MinIO temporary URLs a browser can open** ([Laravel Temporary URLs MinIO](https://github.com/hosni/laravel-temporary-urls-minio) - signs against the internal endpoint, rewrites the host to the public one - **PHP**)

## Open source

Merged pull requests:

### [Laravel](https://github.com/laravel/framework)

| Pull request | Change |
| --- | --- |
| [#61589](https://github.com/laravel/framework/pull/61589) | Add `UnitEnum` to the `Authorizable` contract |
| [#58048](https://github.com/laravel/framework/pull/58048) | Support enums in translator replacements |
| [#57274](https://github.com/laravel/framework/pull/57274) | Fix `@pushIf` when the condition is not a simple expression |
| [#56140](https://github.com/laravel/framework/pull/56140) | Allow `--model` and `--except` on `model:prune` |

| Project | Pull request | Change |
| --- | --- | --- |
| [Docs](https://github.com/laravel/docs) | [#11484](https://github.com/laravel/docs/pull/11484) | Document the route constraint helper methods |
| [Sail](https://github.com/laravel/sail) | [#845](https://github.com/laravel/sail/pull/845) | Point MariaDB volumes at the published paths |
| [Pulse](https://github.com/laravel/pulse) | [#473](https://github.com/laravel/pulse/pull/473) | Cast the Linux memory reading to an int |

### [Symfony](https://github.com/symfony/symfony)

| Pull request | Change |
| --- | --- |
| [#62853](https://github.com/symfony/symfony/pull/62853) | Fix Persian translations |
| [#58470](https://github.com/symfony/symfony/pull/58470) | Add the missing Persian translations |

### Laravel packages

| Project | Pull request | Change |
| --- | --- | --- |
| [Laravel Warrant](https://github.com/patrickjames242/laravel-warrant) | [#1](https://github.com/patrickjames242/laravel-warrant/pull/1) | Add Laravel 13 support |
| [Laravel Query Enrich](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich) | [#19](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich/pull/19) | Exclude development files from the Composer package export |
| [Eloquent Sluggable](https://github.com/cviebrock/eloquent-sluggable) | [#630](https://github.com/cviebrock/eloquent-sluggable/pull/630) | Exclude tests and development files from the Composer dist |
| [Laravel Wallet](https://github.com/bavix/laravel-wallet) | [#1091](https://github.com/bavix/laravel-wallet/pull/1091) | Cast config values to the types the package expects |
| [Laravel Wallet](https://github.com/bavix/laravel-wallet) | [#1090](https://github.com/bavix/laravel-wallet/pull/1090) | Register the observer outside the model `boot` method |
| [Nutgram](https://github.com/nutgram/nutgram) | [#973](https://github.com/nutgram/nutgram/pull/973) | Use the same polling timeout when fetching one update |
| [Laravel Query Enrich](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich) | [#11](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich/pull/11) | Support enums |
| [Laravel Query Enrich](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich) | [#9](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich/pull/9) | Accept `isNull` in `case->when` |
| [Lunar](https://github.com/lunarphp/lunar) | [#2287](https://github.com/lunarphp/lunar/pull/2287) | Use `&&` instead of a bitwise `&` |
| [Laravel Query Enrich](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich) | [#7](https://github.com/SiavashBamshadnia/Laravel-Query-Enrich/pull/7) | Add an `is not` operator |

### PHP

| Project | Pull request | Change |
| --- | --- | --- |
| [License Checker](https://github.com/madewithlove/license-checker-php) | [#50](https://github.com/madewithlove/license-checker-php/pull/50) | Fix the `.allowed-licenses` typo in the README |
| [PHP Docs](https://github.com/php/doc-en) | [#3369](https://github.com/php/doc-en/pull/3369) | Add the missing spaces around `static` |
| [PHP Dotenv](https://github.com/phpdotenv/phpdotenv) | [#501](https://github.com/phpdotenv/phpdotenv/pull/501) | Load `.env` files that start with a UTF-8 BOM |

### Other

| Project | Pull request | Change |
| --- | --- | --- |
| [Acme.sh](https://github.com/acmesh-official/acme.sh) | [#7393](https://github.com/acmesh-official/acme.sh/pull/7393) | Add a DNS API for MizbanCloud |
| [GoBackup Docs](https://github.com/gobackup/gobackup.github.io) | [#14](https://github.com/gobackup/gobackup.github.io/pull/14) | Fix broken links to the storage source files |
| [LiteSpeed Cache](https://github.com/litespeedtech/lscache_wp) | [#693](https://github.com/litespeedtech/lscache_wp/pull/693) | Call `json_decode` as a global function inside the `LiteSpeed` namespace |
| [Mailu](https://github.com/Mailu/Mailu) | [#2935](https://github.com/Mailu/Mailu/pull/2935) | Add a Persian translation |
| [Definitely Typed](https://github.com/DefinitelyTyped/DefinitelyTyped) | [#43725](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/43725) | Type `FancytreeOptions.rtl` as `boolean` |

## What I'm up to:

* Currently working as a **Senior Backend Developer** at [EsfahanAhan](https://github.com/esfahanahan), on Laravel apps, Octane, and the packages those apps depend on
* Before that: Laravel at Dade Negar Jey (Octane / Swoole, Docker, S3, a multilingual platform past a million requests an hour)
* **PHP internals**, when the framework is not the interesting layer

## Tech arsenal:

* **Languages**: PHP, JavaScript, C
* **Frameworks**: [Laravel](https://laravel.com), [Symfony](https://symfony.com)
* **Infrastructure**: Docker, Linux, MinIO, S3
* **Quality**: [PHPUnit](https://github.com/sebastianbergmann/phpunit), [PHPStan](https://github.com/phpstan/phpstan), [PHP CS Fixer](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer), [Pint](https://github.com/laravel/pint), [Mago](https://github.com/carthage-software/mago)
* **Specialties**: framework internals, multi-calendar dates, authorization

**Reach me**: [hosni.hossein@gmail.com](mailto:hosni.hossein@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hosseinhosni) · [X](https://x.com/HosseinHosni)
