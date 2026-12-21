Every release comes with ways to check that a zip is exactly the one that was built and published, and that nobody changed it on the way. You don't have to do this to use the DLLs, but it is quick.

| Check | Shows | Needs |
|---|---|---|
| 1. Checksum | The file is complete and unchanged | Nothing extra (PowerShell) |
| 2. Signature | The checksum list comes from the maintainer | `ssh-keygen` (in Windows 10 and later) |
| 3. Build provenance | The file was built by this repository's GitHub workflow, from a known commit | [GitHub CLI](https://cli.github.com/) |

## 1. Checksum

Download `SHA256SUMS` from the same release, next to the zip. In PowerShell, in that folder:

```powershell
Get-FileHash -Algorithm SHA256 .\php_redis-*.zip
```

Each hash must equal the one on the zip's line in `SHA256SUMS` (open it in Notepad; upper or lower case doesn't matter). On Linux or Git Bash: `sha256sum --check --ignore-missing SHA256SUMS`.

`SHA256SUMS` also lists every DLL inside the zips, so you can check an installed `php_redis.dll` the same way.

## 2. Signature

`SHA256SUMS.sig` is the maintainer's SSH signature of `SHA256SUMS`. In Git Bash (or Linux):

```bash
curl -s https://github.com/pveiga2.keys | sed 's/^/pveiga2 /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I pveiga2 -n file -s SHA256SUMS.sig < SHA256SUMS
```

It prints `Good "file" signature for pveiga2` when the list is genuine.

## 3. Build provenance

With the GitHub CLI installed:

```
gh attestation verify php_redis-<...>.zip --repo pveiga2/phpredis-windows
```

It confirms the file was built by the Manual Build workflow of this repository, and names the commit. It works for every zip and for the DLLs inside them.

## Where the files come from

Each zip's `BUILDINFO.txt` lists the exact source commits of PhpRedis, igbinary and liblzf on GitHub, the LZ4 and Zstd files, the compiler and the PHP version. With those, anyone can build the same versions again; see [For Maintainers](For-Maintainers).
