# PhpRedis for Windows

Ready-made **PHP extensions for talking to Redis** from PHP on Windows, with extra features switched on that the usual downloads leave off.

If your PHP site or app (for example a Laravel app) keeps its cache or its sessions in Redis, PHP needs the **PhpRedis** extension, a file called `php_redis.dll`. This project builds that file for the official PHP for Windows, and adds:

| | What it gives you |
|---|---|
| 🗜️ **Compression** (LZF, LZ4, Zstd) | Cached data takes much less memory in Redis |
| ⚡ **igbinary** (optional) | A faster, more compact way to store PHP values |
| 🧪 **Tested with Redis for Windows** | Every build is checked against the [Redis for Windows](https://github.com/pveiga2/redis-windows) release it names |
| 🔍 **Open and repeatable** | Built from the projects' own source on GitHub, pinned to exact versions, with checksums and a signature |

> **No warranty, no production claim.** These builds are provided "as is", without warranties or conditions of any kind and without liability, under the [Apache License 2.0](https://github.com/pveiga2/phpredis-windows/blob/main/LICENSE). Nobody claims they are fit for production or any other use. Whether and where you use them is your decision. See the [Disclaimer](#disclaimer).

## Get started in 4 steps

```mermaid
flowchart LR
    A["1. Pick the right zip"] --> B["2. Copy the DLL files<br/>into PHP's ext folder"]
    B --> C["3. Add one or two lines<br/>to php.ini"]
    C --> D["4. Restart PHP<br/>and check"]
```

1. **[Choose your download](Choosing-a-Download)**: there are four zips; a short checklist tells you which one is yours.
2. **[Install it](Installing)**: copy one or two files and add a line to `php.ini`.
3. **[Check that it works](Checking-and-Troubleshooting)**: one command shows what is switched on.
4. **Use the features**: in [Laravel](Using-with-Laravel) it is three lines of configuration; in [plain PHP](Using-in-PHP) a few more.

Nothing changes for your app until you switch a feature on. Installing the DLL alone behaves like the standard PhpRedis.

## Pages

| Page | Read it when you want to |
|---|---|
| [Features](Features) | Understand what igbinary and compression do, in plain words |
| [Choosing a Download](Choosing-a-Download) | Find out which of the four zips you need |
| [Installing](Installing) | Put the extension into PHP, step by step |
| [Using with Laravel](Using-with-Laravel) | Turn on compression (and igbinary) for a Laravel cache |
| [Using in PHP](Using-in-PHP) | Use the features in your own PHP code or for PHP sessions |
| [Checking and Troubleshooting](Checking-and-Troubleshooting) | Confirm it works, or fix "unable to load" errors |
| [Verifying a Download](Verifying-a-Download) | Make sure a zip is genuine and unchanged |
| [FAQ](FAQ) | Short answers to common questions |
| [For Maintainers](For-Maintainers) | How the DLLs are built, released and updated |

## What is in this version

| | |
|---|---|
| PhpRedis | 6.3.0 |
| igbinary | 3.2.17RC1 (in the zips "with igbinary") |
| Compression | LZF, LZ4 (1.11.1), Zstd (1.6.0), built into `php_redis.dll` |
| PHP | 8.5.x, 64-bit (x64), official Windows builds, NTS and TS |

Each release lists its exact versions; see [Releases](https://github.com/pveiga2/phpredis-windows/releases).

## Thanks

These DLLs are only a Windows build of other people's work: [PhpRedis](https://github.com/phpredis/phpredis), [igbinary](https://github.com/igbinary/igbinary), [LZ4](https://github.com/lz4/lz4), [Zstandard](https://github.com/facebook/zstd), [liblzf](http://software.schmorp.de/pkg/liblzf.html) and [PHP](https://www.php.net/). Thank you to all of them.

## Disclaimer

This is an independent build. It is not made, endorsed or supported by the PhpRedis, igbinary, PHP, LZ4 or Zstandard projects, or by Redis Ltd. "Redis" is a trademark of Redis Ltd.; "PHP" is a trademark of The PHP Group.

**No warranty, no liability.** Everything in the repository, this wiki and the releases is provided on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including, without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. In no event shall the maintainers or contributors be liable for any damages arising from its use, as set out in sections 7 and 8 of the [LICENSE](https://github.com/pveiga2/phpredis-windows/blob/main/LICENSE).

**No production claim.** Nothing in this wiki, the repository or its release notes says or implies that these DLLs are suitable for production or any other particular use. The tests described here only show that those checks passed when a release was built; they are not a promise about your data, workload or servers. Whether to use these builds, and where, is your own decision and responsibility: test them for your use and keep backups.

The licences of the code the DLLs are made from are listed in [THIRD-PARTY-NOTICES](https://github.com/pveiga2/phpredis-windows/blob/main/THIRD-PARTY-NOTICES.md). This product includes PHP software, freely available from <http://www.php.net/software/>.
