What these DLLs add, in plain words, and what it does for your data.

## How a value gets into Redis

When PHP stores something in Redis (a cached page fragment, a list of products, a user's session), it first turns the value into bytes, and can then shrink those bytes before sending them. When it reads the value back, it does the same in reverse.

```mermaid
flowchart LR
    A["PHP value<br/>(array, object, text)"] -->|"1. serializer<br/>turns it into bytes"| B["bytes"]
    B -->|"2. compression<br/>makes them smaller"| C["fewer bytes"]
    C -->|"3. stored"| R[("Redis")]
```

This project lets you choose a better tool for step 1 (**igbinary**) and switch on step 2 (**compression**). The standard PhpRedis download for Windows only has PHP's own serializer and no compression.

## Compression: LZF, LZ4 and Zstd

Compression makes stored values smaller, so Redis needs less memory and less data travels over the network. PHP does the work, so it costs a little CPU time on each read and write; with these three methods that cost is small.

| Method | In short |
|---|---|
| **Zstd** | Makes values the smallest, and is still fast. Has levels: higher is smaller but slower. Level 1 is a good place to start; without a level, Zstd uses its default (3) |
| **LZ4** | Very fast, makes values a bit larger than Zstd |
| **LZF** | The oldest of the three; fast, similar size to LZ4 |

All three are built into `php_redis.dll`: no extra files are needed.

Compression shines on large or repetitive values: HTML fragments, long lists, JSON-like arrays. Very small values (a counter, a short string) barely change.

## igbinary: a compact serializer

PHP's own serializer writes values as readable text with every key name spelled out. igbinary writes the same value in a compact binary form, and reuses repeated strings, so values are smaller and quicker to read back.

| Serializer | In short |
|---|---|
| **php** (always there) | PHP's standard `serialize()`. Works everywhere, larger output |
| **igbinary** (zips with igbinary) | Smaller and faster for arrays and objects; needs `php_igbinary.dll` loaded |

You can use compression with either serializer.

## How much does it save?

One test value, shaped like a typical cached Laravel value (nested arrays, 50 list items, an HTML fragment and a date), stored in Redis 8.12.2 by the release checks:

| Serializer + compression | Bytes stored | Compared to the default |
|---|---:|---:|
| php, no compression (the default) | 5,795 | 100% |
| igbinary, no compression | 3,749 | 65% |
| php + LZF | 1,293 | 22% |
| php + LZ4 | 1,274 | 22% |
| igbinary + LZ4 | 1,090 | 19% |
| php + Zstd | 640 | 11% |
| igbinary + Zstd | 667 | 12% |

A heavier load test on one Windows PC (32 PHP workers, synthetic Laravel-style cache data, Zstd level 1) gave:

| Serializer + compression | Operations per second | Redis memory |
|---|---:|---:|
| php, no compression | 40,900 | 62.3 MB |
| igbinary, no compression | 44,100 | 50.5 MB |
| php + Zstd 1 | 54,400 | 6.9 MB |
| igbinary + Zstd 1 | 55,700 | 6.8 MB |

What this shows: in these tests, **compression made the biggest difference**, and igbinary added a little on top. Compression also made things *faster*, because less data had to travel to and from Redis. Your numbers depend on your data and hardware, so measure with your own; these are examples, not promises.

## PHP sessions in Redis

PhpRedis includes a session handler, so PHP can keep its sessions in Redis instead of files. It can compress session data too (`redis.session.compression`), and with igbinary you can store sessions in igbinary form. See [Using in PHP](Using-in-PHP#php-sessions-in-redis). Laravel keeps its sessions through its own Redis connection instead; see [Using with Laravel](Using-with-Laravel#sessions).

## What is not included

- **json** and **msgpack** serializers: PhpRedis's Windows build has no switch for them.
- **PHP versions other than 8.5** and **32-bit PHP**: a new PHP version needs its own build.

## One rule to remember

> **Data written with one setting can only be read with the same setting.** If you switch compression or the serializer on, off, or to another method, values already in Redis may no longer read back correctly. Plan a cache clear when you change them (see [Changing settings safely](Using-with-Laravel#changing-settings-safely)).
