# Scoop bucket for p3

[p3](https://github.com/MrLuis/p3) is a Pascal compiler built on LLVM
(ISO 7185, Turbo/Free Pascal and Object Pascal dialects).

```powershell
scoop bucket add p3 https://github.com/MrLuis/scoop-p3
scoop install p3/p3
```

The package is p3's Windows release zip: `p3.exe` with LLVM and lld linked
in, its runtime, its unit library and the MinGW-w64 libraries it links
programs with. Nothing else needs to be installed.

A Windows program built by p3 contains the MinGW-w64 runtime and
winpthreads: distribute it with their notices (`share\doc\p3` in the
package; see `THIRD_PARTY_NOTICES.md` there).

## Updating

`bucket/p3.json` follows p3's newest GitHub release, pre-releases included.
The Excavator workflow checks once a day and commits a new version with its
hash; it can also be run by hand. The Test workflow installs p3 from the
bucket on a clean Windows and builds a program with it.
