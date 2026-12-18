### Hi, I'm Jonathan

I write about web development and security at [jonathansblog.co.uk](https://jonathansblog.co.uk).

**Elsewhere:** [born-creative.co.uk](https://www.born-creative.co.uk) · [LinkedIn](https://www.linkedin.com/in/localhost8080)

## Security research

I look for security and robustness bugs in widely used open-source PHP packages and report them privately to their
maintainers. Each one is listed here once the fix has been released.

### Published advisories

| Package | Issue | Advisory | CVE | Severity |
|---|---|---|---|---|
| [laravel/framework](https://github.com/laravel/framework) | `exists` validation rule bypassed with integer or boolean input on MySQL/MariaDB, fixed in 12.73.0 and 13.43.0 | [GHSA-wwq3-m3j5-wv66](https://github.com/laravel/framework/security/advisories/GHSA-wwq3-m3j5-wv66) | [CVE-2026-142643](https://www.cve.org/CVERecord?id=CVE-2026-142643) | Medium |
| [laminas/laminas-diactoros](https://github.com/laminas/laminas-diactoros) | CR/LF in a URI host reaches the `Host` header (header injection), plus related URI host and authority issues, fixed in 3.9.1 and 3.10.1 | [GHSA-j3w3-jvjp-wgcf](https://github.com/laminas/laminas-diactoros/security/advisories/GHSA-j3w3-jvjp-wgcf) | pending | Medium |
| [league/csv](https://github.com/thephpleague/csv) | `CharsetConverter` buffers the rest of the stream after one invalid byte (CPU and memory DoS), fixed in 9.28.1 and 9.29.1 | [GHSA-m9j4-54gj-jvf8](https://github.com/thephpleague/csv/security/advisories/GHSA-m9j4-54gj-jvf8) | pending | Medium |
| [nesbot/carbon](https://github.com/CarbonPHP/carbon) | `CarbonInterval::fromString()` takes quadratic time in the number of parts (CPU exhaustion), fixed in 3.15.2 | [GHSA-5m4p-gmwq-gpww](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5m4p-gmwq-gpww) | [CVE-2026-140253](https://www.cve.org/CVERecord?id=CVE-2026-140253) | Medium |
| [nesbot/carbon](https://github.com/CarbonPHP/carbon) | `isoFormat()` and `translatedFormat()` take quadratic time in the format length (CPU exhaustion), fixed in 3.15.2 | [GHSA-2v85-79j8-g549](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-2v85-79j8-g549) | [CVE-2026-141398](https://www.cve.org/CVERecord?id=CVE-2026-141398) | Medium |

### Fixes released upstream

| Project | Report | Fix |
|---|---|---|
| [stripe/stripe-php](https://github.com/stripe/stripe-php) | [#2189](https://github.com/stripe/stripe-php/issues/2189) `update_certs.php` replaced Stripe's curated CA bundle with the full Mozilla bundle | [#2198](https://github.com/stripe/stripe-php/pull/2198) removed the updater (10 Nov 2026), with matching changes in [stripe-python](https://github.com/stripe/stripe-python/pull/1973) and [stripe-ruby](https://github.com/stripe/stripe-ruby/pull/2030) |
| [Seldaek/monolog](https://github.com/Seldaek/monolog) | Three private reports (9 Nov 2026): `LineFormatter` expanded placeholder-like text inside logged values and could strip the rest of the line; `SyslogFormatter` let a line break in a message start a second syslog record; `RedactingFormatter` missed secrets held in objects and in some escaped spellings | [#2099](https://github.com/Seldaek/monolog/pull/2099), [#2098](https://github.com/Seldaek/monolog/pull/2098) and [#2100](https://github.com/Seldaek/monolog/pull/2100), released as security fixes in [3.13.0](https://github.com/Seldaek/monolog/releases/tag/3.13.0) (16 Nov 2026) |
| [Seldaek/monolog](https://github.com/Seldaek/monolog) | A private report (17 Nov 2026) and a public PR: `DeduplicationHandler` kept its default store in the shared temp dir, writable by other users of the host; `MailHandler` picked HTML or plain text from the first byte of the body, so a log message starting with `<` turned a plain-text mail into HTML | [#2109](https://github.com/Seldaek/monolog/pull/2109) and [#2105](https://github.com/Seldaek/monolog/pull/2105), released as security fixes in [3.14.0](https://github.com/Seldaek/monolog/releases/tag/3.14.0) (15 Dec 2026) |
| [nesbot/carbon](https://github.com/CarbonPHP/carbon) | Follow-ups to the two Carbon advisories: `createFromTimestamp()` and `parse()` read numeric strings in scientific notation such as `"1e5"` as the wrong timestamp; oversized or malformed input escaped as `TypeError`, `ValueError` or a PHP warning instead of a Carbon exception; the CI workflows ran with a write-capable token | [#175](https://github.com/CarbonPHP/carbon/pull/175), [#176](https://github.com/CarbonPHP/carbon/pull/176) and [#174](https://github.com/CarbonPHP/carbon/pull/174), released in [3.16.0](https://github.com/CarbonPHP/carbon/releases/tag/3.16.0) (17 Dec 2026) |
| [league/csv](https://github.com/thephpleague/csv) | Follow-ups to the `CharsetConverter` advisory: a multibyte character split next to an invalid byte became `??`; a BOM was looked for at every chunk, so BOM-like bytes were stripped from the middle of a file; `SwapDelimiter` put stray bytes in front of the first field after a rewind | [#613](https://github.com/thephpleague/csv/pull/613), [#614](https://github.com/thephpleague/csv/pull/614) and [#616](https://github.com/thephpleague/csv/pull/616), released in [9.30.0](https://github.com/thephpleague/csv/releases/tag/9.30.0) (26 Nov 2026) |

### Earlier open source

| Project | Contribution |
|---|---|
| [dancryer/PHPCI](https://github.com/dancryer/PHPCI) | [#239](https://github.com/dancryer/PHPCI/pull/239) support for the `committer` parameter (merged 2013) |
| [Nova-BI/nova-dashboard-manager](https://github.com/Nova-BI/nova-dashboard-manager) | [#23](https://github.com/Nova-BI/nova-dashboard-manager/pull/23) fix the type of `$visualisationTypes` (merged 2021) |

**My own projects:** [multiloquent](https://github.com/localhost8080/multiloquent), a WordPress theme maintained since 2013 · [xml-sitemap-to-html](https://github.com/localhost8080/xml-sitemap-to-html), a sitemap-to-HTML script
