Installing takes a few minutes. You copy one or two files and add a line or two to `php.ini`. You need to be able to change files in the PHP folder (usually as an administrator) and to restart the web server or PHP.

Not sure which zip to use? See [Choosing a Download](Choosing-a-Download) first.

## 1. Find PHP's folders

Run this with the `php.exe` your site uses:

```
php --ini
```

It prints the `php.ini` in use, for example:

```
Loaded Configuration File:         C:\php\php.ini
```

The extensions folder is usually `ext` inside the PHP folder (`C:\php\ext`). If `php.ini` sets `extension_dir`, that folder is the one to use.

> **Tip:** a site can use a different PHP from the one on the command line. If in doubt, open a phpinfo() page of the site and look at **Loaded Configuration File** and **extension_dir**.

## 2. Stop what uses PHP

Windows can't replace a DLL that a running program is using. Stop the web server or PHP first, for example:

- **nginx with php-cgi**: stop the `php-cgi.exe` processes (or the service that runs them).
- **IIS**: stop the site's application pool, or run `iisreset /stop`.
- **Apache** or **FrankenPHP**: stop the service or the program.

## 3. Copy the files

1. Unzip the download. Inside you find one folder with the same name as the zip.
2. Copy from that folder into PHP's `ext` folder:
   - **Zip with igbinary:** `php_redis.dll` **and** `php_igbinary.dll`
   - **Zip without igbinary:** `php_redis.dll` only
3. If Windows asks to replace an existing `php_redis.dll` (or `php_igbinary.dll`), say yes. Keep a copy of the old one somewhere else if you may want to go back.

## 4. Add the lines to php.ini

Open `php.ini` in a text editor (as administrator) and look for existing `extension=redis` or `extension=igbinary` lines. If they are there, keep one of each. Then make sure these lines are present. They are also in `php.ini-snippet.txt` in the zip.

**Zip with igbinary** (igbinary must come first):

```ini
extension=igbinary
extension=redis
```

**Zip without igbinary:**

```ini
extension=redis
```

Remove or comment out (`;extension=igbinary`) an igbinary line if you use the zip without igbinary and nothing else needs igbinary.

## 5. Start again and check

Start the web server or PHP again, then run:

```
php --ri redis
```

You should see, among other lines:

| Zip | `Available serializers` | `Available compression` |
|---|---|---|
| With igbinary | `php, igbinary` | `lzf, zstd, lz4` |
| Without igbinary | `php` | `lzf, zstd, lz4` |

On a phpinfo() page, the **redis** section shows the same. If PHP shows a warning instead, see [Checking and Troubleshooting](Checking-and-Troubleshooting).

## Updating to a newer release

Same steps: stop PHP, replace the DLLs with the ones from the new zip (all files from the same zip), start PHP, check. `php.ini` normally needs no change.

## Going back

Stop PHP, put the old DLLs back (or remove the `extension=` lines), start PHP. Data written with compression or igbinary can only be read with those switched on, so turn those settings off in your app first, or clear the cache (see [Using with Laravel](Using-with-Laravel#changing-settings-safely)).

Next: switch the features on in [Laravel](Using-with-Laravel) or in [plain PHP](Using-in-PHP).
