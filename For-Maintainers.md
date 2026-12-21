How the DLLs are built and released. You only need this page to build them yourself or to make a release. The full details are in the repository's [README](https://github.com/pveiga2/phpredis-windows#building).

## How a build works

```mermaid
flowchart TD
    L["toolchain/phpredis.lock<br/>exact versions, commits and checksums"] --> S["Get the sources from GitHub<br/>PhpRedis, igbinary, liblzf"]
    L --> D["Download PHP, PHP SDK,<br/>LZ4 and Zstd, check checksums"]
    S --> B["Build igbinary, then PhpRedis twice<br/>with igbinary and without"]
    D --> B
    B --> C["Self-check in the official php.exe<br/>(NTS and TS)"]
    C --> Z["Four zips + SHA256SUMS"]
```

- **Everything is pinned.** Source code is taken with git at fixed commits; the build checks that each release tag still points to that commit and that every file matches a checksum. Downloads are checked by SHA-256.
- **Our only change** to the upstream code is a patch to PhpRedis's Windows build file that adds the compression switches and links igbinary as a separate DLL.
- **Same result everywhere.** A build on a PC and a build on GitHub use the same script and the same pinned inputs.

## Building on a PC

Needs Windows, **Visual Studio 2022 Build Tools** (C++ x64 and a Windows SDK) and **git** (Git for Windows, or the git that comes with SourceTree). Then double-click `build-phpredis.bat` in the repository folder. The first run downloads about 100 MB and takes about 10 minutes. The results are in `work\phpredis-<version>-php<php>\dist\` next to the checkout.

## Making a release

1. In the repository, **Actions > Manual Build > Run workflow**, on `main`. Without "Publish" it only builds and tests, and keeps the zips for 14 days.
2. With **Publish** ticked, it also creates GitHub build provenance for every file and publishes the release. The tag is `<PhpRedis version>-php<PHP minor>-r<build number>`, for example `6.3.0-php8.5-r1`; the number goes up by itself.
3. The maintainer then signs `SHA256SUMS` and attaches `SHA256SUMS.sig` (see [Verifying a Download](Verifying-a-Download)).

Each build is tested against the Redis for Windows release named in the workflow (`TEST_REDIS_*`).

## Updating versions

Change versions only in `toolchain/phpredis.lock`. The README's [Updating](https://github.com/pveiga2/phpredis-windows#updating) section says what each kind of update needs.
