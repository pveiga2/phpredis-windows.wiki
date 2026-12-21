## Do I have to change my code?

No. With the DLLs installed and no settings changed, everything works as with the standard PhpRedis. The extra features only work once you switch them on ([Laravel](Using-with-Laravel), [plain PHP](Using-in-PHP)).

## Why don't the standard PECL downloads have this?

PhpRedis's Windows build file has no switches for compression, so the official Windows DLLs are built without it. igbinary support is left out on purpose there, so that the download works without any other extension. This project adds the switches with a small patch to that build file and leaves the PhpRedis code itself unchanged.

## Which zip should I take?

See [Choosing a Download](Choosing-a-Download). In short: match NTS or TS to your PHP, and take "with igbinary" only if you use or want igbinary.

## Which settings should I use?

That depends on your data, and the choice is yours. In the tests on the [Features](Features#how-much-does-it-save) page, Zstd at level 1 gave the smallest data and the most throughput, with or without igbinary. Try your own data: switch it on in a test setup, warm up the cache, and compare Redis's memory use.

## igbinary 3.2.17RC1 has "RC" in its name. Is it a test version?

It is the first igbinary release that supports PHP 8.5. PECL, PHP's extension site, lists it as **stable**; on GitHub it is marked as a pre-release. A newer igbinary release will be picked up in a later build.

## Can I keep my existing php_igbinary.dll?

Use the `php_igbinary.dll` from the same zip as `php_redis.dll`. The two are built together and checked together.

## Does it work with PHP 8.6, 8.4 or 32-bit PHP?

No. A PHP extension only loads into the PHP version (8.5), kind (NTS or TS) and architecture (x64) it was built for. PHP 8.6 needs a build with newer build tools; it is planned for later.

## Does it work with other Redis servers?

PhpRedis is a client that talks the standard Redis protocol, so it is not tied to one server. Each release, though, is only tested against the [Redis for Windows](https://github.com/pveiga2/redis-windows) release named in its notes.

## Does it work with FrankenPHP?

FrankenPHP uses a thread-safe (TS) PHP, so it needs a **TS** zip, and the PHP inside FrankenPHP must be 8.5. A phpinfo() page served by FrankenPHP shows both (**PHP Version** and **Thread Safety**).

## Is there a json or msgpack serializer?

No. PhpRedis's Windows build has no switch for them.

## Can I use these builds in production?

That is your decision. They come with no warranty and no claim that they suit production or any other use. Please read the [Disclaimer](Home#disclaimer) and test them with your own setup first.

## Where can I report a problem?

- **Security problems:** privately, as the [security policy](https://github.com/pveiga2/phpredis-windows/blob/main/SECURITY.md) explains.
- **Problems in PhpRedis or igbinary themselves** (also on Linux): to the [PhpRedis](https://github.com/phpredis/phpredis) or [igbinary](https://github.com/igbinary/igbinary) projects.

## What does it cost, and what is the licence?

Nothing. The scripts and documentation are under the [Apache License 2.0](https://github.com/pveiga2/phpredis-windows/blob/main/LICENSE); the DLLs carry the licences of the code they are made from, listed in [THIRD-PARTY-NOTICES](https://github.com/pveiga2/phpredis-windows/blob/main/THIRD-PARTY-NOTICES.md).
