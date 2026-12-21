Each release has **four zips**. You need exactly one of them. Two questions decide which.

```mermaid
flowchart TD
    Q1{"Is your PHP<br/>NTS or TS?"}
    Q1 -->|NTS| Q2{"Use igbinary?"}
    Q1 -->|TS| Q3{"Use igbinary?"}
    Q2 -->|Yes| A["NTS zip<br/>with igbinary"]
    Q2 -->|No or not sure| B["NTS zip<br/>without igbinary"]
    Q3 -->|Yes| C["TS zip<br/>with igbinary"]
    Q3 -->|No or not sure| D["TS zip<br/>without igbinary"]
```

| | With igbinary | Without igbinary |
|---|---|---|
| **NTS** | `php_redis-6.3.0-igbinary-3.2.17RC1-8.5-nts-vs17-x64.zip` | `php_redis-6.3.0-8.5-nts-vs17-x64.zip` |
| **TS** | `php_redis-6.3.0-igbinary-3.2.17RC1-8.5-ts-vs17-x64.zip` | `php_redis-6.3.0-8.5-ts-vs17-x64.zip` |

The version numbers in the names change with each release.

## Question 1: NTS or TS?

PHP for Windows comes in two kinds, and an extension must match the kind of PHP it goes into.

| Kind | Short for | Usually used with |
|---|---|---|
| **NTS** | Non-Thread-Safe | nginx or IIS running PHP through `php-cgi.exe` (FastCGI), and the command line |
| **TS** | Thread-Safe | Apache (`php8apache2_4.dll`), FrankenPHP |

To find out which one you have, use one of these:

- **The PHP folder name** you downloaded from windows.php.net: `php-8.5.14-nts-Win32-vs17-x64` is NTS; without `nts` (`php-8.5.14-Win32-vs17-x64`) it is TS.
- **A command**, run with the `php.exe` your site uses:
  ```
  php -v
  ```
  The first line ends with `(NTS Visual C++ 2022 x64)` for NTS or `(ZTS Visual C++ 2022 x64)` for TS. ZTS means the same as TS.
- **A phpinfo() page** of your site: the line **Thread Safety** says `disabled` (NTS) or `enabled` (TS). This is the surest way for FrankenPHP or Apache, because it shows the PHP that actually serves your site.

While you are there, check the PHP version too: it must be **8.5.something** and **x64**. These DLLs don't load into PHP 8.4, 8.6 or 32-bit PHP.

## Question 2: with or without igbinary?

igbinary is a second extension that stores PHP values in a more compact way (see [Features](Features)).

| Choose | When |
|---|---|
| **With igbinary** (zip name contains `igbinary`) | Your app already uses igbinary (for example `'serializer' => Redis::SERIALIZER_IGBINARY` in Laravel, or `session.serialize_handler = igbinary` in `php.ini`), or you want to try it |
| **Without igbinary** | You only want compression, you want a single DLL with nothing else to load, or you are not sure |

If you are unsure, start **without igbinary**. Compression alone gives most of the memory savings (see [Features](Features#how-much-does-it-save)), and you can switch later.

> **Watch out:** if your app stores data with igbinary today and you install the zip without igbinary, it can no longer read that data. Check your settings first, or clear the cache when you switch (see [Using with Laravel](Using-with-Laravel#changing-settings-safely)).

## What is in each zip

Each zip holds one folder with the same name as the zip.

| File | In the zips with igbinary | In the zips without |
|---|---|---|
| `php_redis.dll` | ✅ | ✅ |
| `php_igbinary.dll` | ✅ | |
| `php.ini-snippet.txt`: the lines to add to `php.ini` | ✅ | ✅ |
| `BUILDINFO.txt`: exact versions and how it was built | ✅ | ✅ |
| `THIRD-PARTY-NOTICES.txt` and `licenses\` | ✅ | ✅ |

The two `php_redis.dll` files are **different builds**. Keep the files of one zip together and don't mix them with files from another zip.

Next: [Installing](Installing).
