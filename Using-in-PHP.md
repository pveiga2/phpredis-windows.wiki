How to use compression and igbinary from your own PHP code, and how to keep PHP's sessions in Redis. Using Laravel? See [Using with Laravel](Using-with-Laravel) instead.

## In your code

Switch the features on per connection with `setOption`, right after connecting:

```php
<?php
$redis = new Redis();
$redis->connect('127.0.0.1', 6379);

// Compression (both kinds of zip)
$redis->setOption(Redis::OPT_COMPRESSION, Redis::COMPRESSION_ZSTD);
$redis->setOption(Redis::OPT_COMPRESSION_LEVEL, 1);

// igbinary (only with a zip "with igbinary")
$redis->setOption(Redis::OPT_SERIALIZER, Redis::SERIALIZER_IGBINARY);

$redis->set('greeting', ['hello' => 'world', 'when' => time()]);
print_r($redis->get('greeting'));   // the same array comes back
```

From then on, `set`, `get`, `mSet`, `mGet`, hashes, lists and so on compress and serialize values for you. Keys are never compressed, and counters (`incr`, `incrBy`) keep working on plain numbers.

| Option | Values |
|---|---|
| `Redis::OPT_COMPRESSION` | `Redis::COMPRESSION_NONE` (default), `COMPRESSION_LZF`, `COMPRESSION_LZ4`, `COMPRESSION_ZSTD` |
| `Redis::OPT_COMPRESSION_LEVEL` | Zstd: 1 (fast) to 22 (smallest); LZ4: 1 to 12 (higher = smaller, slower) |
| `Redis::OPT_SERIALIZER` | `Redis::SERIALIZER_NONE` (default: plain strings), `SERIALIZER_PHP`, `SERIALIZER_IGBINARY` |

Code that should run with both kinds of zip can check first:

```php
if (defined('Redis::SERIALIZER_IGBINARY')) {
    $redis->setOption(Redis::OPT_SERIALIZER, Redis::SERIALIZER_IGBINARY);
} else {
    $redis->setOption(Redis::OPT_SERIALIZER, Redis::SERIALIZER_PHP);
}
```

Every program that reads the same keys must use the same options, or it gets unreadable bytes back. See [Features](Features#one-rule-to-remember).

## PHP sessions in Redis

PhpRedis can store PHP's sessions in Redis instead of files, so several PHP processes or servers share them. Add to `php.ini`, then restart PHP:

```ini
session.save_handler = redis
session.save_path = "tcp://127.0.0.1:6379?database=2"

; Optional: compress session data (lzf, lz4 or zstd)
redis.session.compression = zstd
redis.session.compression_level = 1

; Optional, only with a zip "with igbinary": store sessions in igbinary form
session.serialize_handler = igbinary
```

| Part of `session.save_path` | Meaning |
|---|---|
| `tcp://127.0.0.1:6379` | Where Redis runs |
| `database=2` | Which Redis database to use (pick one that nothing else flushes) |
| `auth=yourpassword` | Add with `&` if Redis needs a password |
| `prefix=myapp_sess:` | Start of the session keys (default `PHPREDIS_SESSION:`) |

Sessions written before the change are lost once (users log in again).

To stop two requests of the same user from overwriting each other's session changes, PhpRedis can lock sessions: `redis.session.locking_enabled = 1`. It is off by default.

## A quick test script

The repository has a test script that tries every serializer and compression method against a running Redis, and cleans up after itself:

```
php tests\smoke.php --port=6379 --db=15
php tests\smoke.php --no-igbinary --port=6379 --db=15
```

The second line is for a zip without igbinary. It writes only keys starting with `smoke:` in the chosen database, and deletes them at the end. Download it from the [repository](https://github.com/pveiga2/phpredis-windows/blob/main/tests/smoke.php).
