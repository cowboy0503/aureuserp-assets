# zf1-future: a trusted replacement for our Zend Framework 1

**For:** Board of directors and development team
**Date:** 30 December 2026
**Status:** Internal. Section 8 mentions open security issues, so please do not share this outside the company.

## 1. Summary

**We recommend replacing our Zend Framework 1 (ZF1) with zf1-future.**

The original ZF1 has had no official support since September 2016. zf1-future is an open-source project that continues it. It keeps the framework our application is built on, and adds security patches, support for current PHP versions and ongoing maintenance.

| What we need | What zf1-future provides |
|---|---|
| Security patches | Fixes for serious flaws, including SQL injection and remote code execution |
| Active maintenance | 11 releases in 2026, the latest on 29 November |
| Current PHP | Supported and tested on PHP 7.4 to 8.5, with 8.6 already in testing |
| Protection of our investment | Same class names and structure, so we keep our existing code |
| Proven use | About 360,000 installs a month and 5.4 million in total |

## 2. Security patches

### Critical and high-impact fixes

| Fix | What could have happened | What changed | Version |
|---|---|---|---|
| **SQL injection in sorting and grouping** | An attacker could run database commands through something as simple as a sort option in a web address | Text that looks like a database function is now refused. Developers must mark such expressions explicitly. | 1.27.2, November 2026 |
| **Remote code execution (CVE-2021-3007)** | Specially crafted data could make the server run an attacker's code | The affected class now checks its data before acting on it | 1.18.10, January 2021 |
| **Code injection through outgoing email** | A crafted sender address could pass extra commands to the server's mail program | The sender address must be a valid email address | 1.22.0, January 2023, refined in 1.23.x |

### Stronger protection

| Area | Improvement | Version |
|---|---|---|
| Stored data | Data the framework saves for itself can no longer create program objects when read back, which closes a common attack route | 1.26.0 |
| Stored data in our own code | New option to list which object types may be restored | 1.26.0 |
| Encryption | AES-256 replaces the outdated RC4 cipher as the default for OpenSSL encryption | 1.26.1 |
| Random numbers | Corrected secure random number generation in the cryptography component | 1.26.1 |
| Login sessions | Strict session mode can be switched on, so session IDs invented by an attacker are rejected. It also works with custom session storage since 1.27.2. | 1.25.3 |
| Cookies | SameSite support, which helps block cross-site request attacks | 1.18.4 and 1.24.0 |
| Encrypted email connections | TLS 1.2, then TLS 1.3 | 1.21.0 and 1.24.1 |
| Email login | OAuth 2.0 for Gmail and Microsoft 365, where passwords are no longer accepted | 1.26.0 |
| Bot protection | Google reCAPTCHA v2/v3, Cloudflare Turnstile and hCaptcha | 1.26.0 |
| Input checks | Text with invalid characters can no longer bypass the maximum length check | 1.25.3 |

### Earlier protections are kept

zf1-future is built on the last official ZF1 release (1.12.20), so it includes the security fixes published up to that point. These cover SQL injection, malicious XML files, and injected email and web headers.

### We checked the main fixes ourselves

We ran the current code on PHP 8.4 with sample attacks:

| Sample attack | Result |
|---|---|
| SQL injection through sorting and grouping | Blocked or made harmless |
| The CVE-2021-3007 technique | Did not work |
| Malicious XML that tries to read server files | Blocked |
| Injected headers in web requests | Blocked |
| Injected headers in email subjects and addresses | Line breaks removed, so the attack fails |

## 3. How security problems are handled

- **Private reporting.** A published policy gives researchers a private, encrypted way to report problems.
- **Clear announcements.** The SQL injection fix came with a dedicated security release, upgrade instructions and a temporary fallback setting.
- **Automatic alerts.** That fix is listed in the public PHP security database, so the standard `composer audit` tool can warn us if we run an affected version.

## 4. Active maintenance

| Measure | Result |
|---|---|
| Releases in 2026 | 11 |
| Code changes in 2026 | 362 |
| Merged contributions | 452 in total, 185 of them in 2026 |
| Open issues and contributions waiting | 0 |
| Contributor names since 2018 | About 160 |
| Automated tests | About 14,500 test functions |

- **Every change is tested** automatically on each PHP version from 7.4 to 8.6. All of these tests passed on the latest code.
- **Further automated checks** cover code quality, coding standards and several database types.
- **Changes are documented** in a change log and a separate list of breaking changes, so we can plan each update.
- **One lead maintainer does most of the current work.** The licence allows us to keep and patch our own copy, so we are never locked out of the code.

## 5. Ready for current and future PHP

Running on a supported PHP version is a security benefit in itself, because PHP receives its own security fixes.

| PHP version | PHP security support ends | zf1-future |
|---|---|---|
| 8.3 | 31 December 2027 | Supported |
| 8.4 | 31 December 2028 | Supported |
| 8.5 | 31 December 2029 | Supported |
| 8.6 | 31 December 2030 | Experimental, tests passing |

Moving to PHP 8.5 would give us a supported PHP version for the next three years.

## 6. Other benefits

- **Small change, quick benefit.** Class names and structure stay the same, so most of our code should work as it is.
- **Our knowledge stays useful.** The team keeps working with a framework it already knows.
- **Simple installation.** It installs through Composer and is declared as a direct replacement for the original ZF1 package.
- **No licence cost.** It uses the open-source BSD-3-Clause licence, which allows commercial use and changes.
- **Up-to-date data.** Country, language and date formats now use 2025–2026 data instead of 2014 data. The list of internet domain endings was updated in November 2026.
- **Better reliability.** Fixes cover cache files damaged by simultaneous writes, database error handling and slow downloads of large responses.
- **Used in real products.** OpenMage, an online shop platform, and Seiden PHP+ for IBM i both use it.

## 7. Adoption plan

1. **Check.** List the framework components we use.
2. **Trial.** Install zf1-future 1.28.0 or later on a copy of the application and run all tests.
3. **Go live.** Release it on PHP 8.4 or 8.5, with a way to roll back.
4. **Stay current.** Install new releases promptly, because security fixes go only to the latest version. Run `composer audit` on every build.
5. **Stay in control.** Keep our own copy of the framework, and review the project's health every six months.

## 8. Notes for the development team

**Code changes to expect**
- `order('RAND()')` and `group('YEAR(created)')` now throw an exception. Use `new Zend_Db_Expr('RAND()')`, and never build one from user input.
- Do not leave `Zend_Db_Select::setStringExpressionsAllowed(true)` on, because it brings back the SQL injection risk.
- Version 1.28.0 removes components for services that have closed, such as `Zend_Amf`, `Zend_Service_Yahoo`, `Zend_Mobile_Push_Gcm` and reCAPTCHA v1.
- SQL Server paging needs SQL Server 2012 or later.

**Settings to apply before going live**

Our tests found a few issues that are still open in the current version. Each has a simple precaution:

| If we use | Precaution |
|---|---|
| The standard request handling (most ZF1 applications) | Block the `X-Original-URL` and `X-Rewrite-URL` request headers at the web server, unless our IIS setup needs them |
| `Zend_Http_Client` with `setAuth()` | Set `maxredirects` to 0 and handle redirects in our code. Call `setAuth(false)` and set the address again before reusing the client. |
| Digest login (`Zend_Auth_Adapter_Http`) | Use another login method over HTTPS |
| `Zend_Cache_Backend_Static` | Check the page address before caching, or use another cache backend |

We should report these privately to the maintainer at info@develart.cz.

**Scope of our checks:** we reviewed the code as of 8 December 2026 and ran targeted tests. This was not a full security audit, and our own application has not been tested with zf1-future yet.

## 9. Decisions requested

1. Approve zf1-future as the replacement for our Zend Framework 1.
2. Approve time for the check, trial and go-live steps.
3. Name an owner for ongoing updates.
