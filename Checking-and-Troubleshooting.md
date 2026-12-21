How to see that the extension works, and what to do when PHP complains.

## Is it working?

Run with the `php.exe` your site uses:

```
php --ri redis
```

Look for these lines:

| Line | Zip with igbinary | Zip without igbinary |
|---|---|---|
| `Redis Version` | `6.3.0` | `6.3.0` |
| `Available serializers` | `php, igbinary` | `php` |
| `Available compression` | `lzf, zstd, lz4` | `lzf, zstd, lz4` |

`php -m` lists the loaded extensions: `redis` (and `igbinary`) should be there.

For the web server, create a file `info.php` in the site's folder with `<?php phpinfo();`, open it in the browser, look for the **redis** section, then **delete the file again** (it shows details about your server to anyone).

## Common messages and fixes

PHP writes startup problems to its error log, to the screen of `php -v`, or to the web server's log.

| PHP says | What it means | Fix |
|---|---|---|
| `Unable to load dynamic library 'redis'` ... `The specified module could not be found` | PHP can't find `php_redis.dll`, or (zip with igbinary) can't find `php_igbinary.dll` | Check the files are in the `ext` folder that `php --ini` and `extension_dir` point to. With the igbinary zip, copy both DLLs and put `extension=igbinary` **before** `extension=redis` |
| `Cannot load module "redis" because required module "igbinary" is not loaded` | igbinary is loaded after redis, or not at all | Put `extension=igbinary` above `extension=redis` |
| `Module compiled with module API=...` `PHP compiled with module API=...` | The DLL is for another PHP version | Use PHP 8.5.x, or wait for a build for your PHP version |
| `Module compiled with build ID=...NTS...` `PHP compiled with build ID=...TS...` (or the other way round) | NTS DLL in a TS PHP, or the other way round | Take the other zip; see [Choosing a Download](Choosing-a-Download#question-1-nts-or-ts) |
| `%1 is not a valid Win32 application` | 32-bit PHP | These DLLs need 64-bit (x64) PHP |
| `Module "redis" is already loaded` | `extension=redis` appears twice (maybe in two ini files) | Keep one. `php --ini` lists every ini file PHP reads |
| Laravel: `Class "Redis" not found` | The PHP that runs the site has no redis extension | Install into the PHP the site uses (check with a phpinfo() page), then restart it |
| Laravel: `Undefined constant Redis::SERIALIZER_IGBINARY` | The zip without igbinary is installed | Remove the `serializer` line, or install the zip with igbinary |
| Values come back as strange characters, or `unserialize()` errors | Data was written with other compression or serializer settings | Clear the cache after changing settings; see [Changing settings safely](Using-with-Laravel#changing-settings-safely) |

## Still stuck?

- Check `BUILDINFO.txt` in the zip: it names the exact PHP version and kind (NTS or TS) the DLLs are for.
- Start PHP from a command prompt with `php -v`: startup errors appear right there.
- Questions about PhpRedis or igbinary themselves belong to their projects: [PhpRedis](https://github.com/phpredis/phpredis), [igbinary](https://github.com/igbinary/igbinary).
- Security problems: see the [security policy](https://github.com/pveiga2/phpredis-windows/blob/main/SECURITY.md).
