Laravel talks to Redis through PhpRedis, so after [installing](Installing) the DLLs you only change configuration. Nothing changes until you do.

This page uses the standard Laravel `config/database.php`. The examples were written for Laravel 13, and work the same way in recent Laravel versions.

## The three settings

| Setting | What it does | Values |
|---|---|---|
| `compression` | Shrinks values before storing them | `Redis::COMPRESSION_ZSTD`, `Redis::COMPRESSION_LZ4`, `Redis::COMPRESSION_LZF` |
| `compression_level` | How hard to compress (Zstd: 1 is fast, higher is smaller) | a number, for example `1` |
| `serializer` | How PHP values become bytes | `Redis::SERIALIZER_IGBINARY` (zips with igbinary only), `Redis::SERIALIZER_PHP` |

See [Features](Features) for what each one means.

## Turn it on for the cache

Laravel normally has two Redis connections: `default` (used by queues, sessions and your own Redis calls) and `cache` (used by `Cache::`). The safest start is to change **only the `cache` connection**.

In `config/database.php`, find the `cache` connection under `redis` and add the settings at the end:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    // 'options' => [...], 'default' => [...],

    'cache' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'username' => env('REDIS_USERNAME'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_CACHE_DB', '1'),

        // Added: compression (works with both kinds of zip)
        'compression' => Redis::COMPRESSION_ZSTD,
        'compression_level' => 1,

        // Added: igbinary (only with a zip "with igbinary")
        'serializer' => Redis::SERIALIZER_IGBINARY,
    ],

],
```

With a zip **without igbinary**, leave out the `serializer` line. `Redis::SERIALIZER_IGBINARY` doesn't exist there, and Laravel would stop with an error about an undefined constant.

Make sure `REDIS_CLIENT` is `phpredis` (the default), not `predis`.

Then:

1. If you use config caching, rebuild it: `php artisan config:cache`.
2. Clear the cache once, so no old values are left: `php artisan cache:clear`.
3. Reload PHP (restart `php-cgi`, FrankenPHP or the application pool), so every worker uses the new settings.

## Changing settings safely

> **Values written with one setting can't be read reliably with another.** Every time you switch compression or the serializer on, off or to another method, plan for old values.

| What is stored with the changed connection | What to do |
|---|---|
| Cache | Run `php artisan cache:clear` right after the change. The cache fills up again by itself |
| Sessions | Users get logged out once. Change it at a quiet time |
| Queued jobs | Don't change it while jobs are waiting. Better: leave queues out of it (see below) |

`php artisan cache:clear` empties the whole cache database (`REDIS_CACHE_DB`), so keep other data out of that database.

Changing the setting back works the same way: switch it, then clear the cache.

## Sessions

With `SESSION_DRIVER=redis`, Laravel keeps sessions in the Redis connection named by `SESSION_CONNECTION` in `.env`. When that is empty, it uses the `default` connection.

To compress sessions too, without touching queues, give them their own connection and database:

1. In `config/database.php`, add a `session` connection next to `cache`: a copy of `cache` with `'database' => env('REDIS_SESSION_DB', '2')` and the same added settings.
2. In `.env`: `SESSION_CONNECTION=session`
3. Rebuild the config cache and reload PHP. Everyone is logged out once.

Don't point sessions at the `cache` connection: `php artisan cache:clear` would then log everyone out.

## Queues

Keep the connection that queues use (normally `default`) **without** `serializer` and `compression`. Laravel's queue and Horizon read some Redis data directly, and people have reported errors when serializer or compression settings were applied to every connection (for example [laravel/horizon#1462](https://github.com/laravel/horizon/issues/1462)). Queue payloads are short-lived, so there is little to gain anyway.

This is also why the examples here add the settings to single connections, and not to the shared `options` block, which applies to all of them.

## Check it

After a page has been visited, look at a cached value's size with `redis-cli` (from the Redis for Windows zip), for example:

```
redis-cli -n 1 --scan --pattern "*" | more
redis-cli -n 1 MEMORY USAGE "<one of the keys>"
```

Or compare `used_memory_human` from `redis-cli INFO memory` before and after a cache warm-up. Compressed values also look like unreadable bytes in `redis-cli GET`, which is expected.

More checks: [Checking and Troubleshooting](Checking-and-Troubleshooting).
