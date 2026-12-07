# PhpStorm

Backups of PhpStorm JVM and IDE-level configuration.

Captured against **PhpStorm 2026.3** on **Windows 11 64-bit**.

## Files

- **`phpstorm64.exe.vmoptions`** — JVM options (heap). Filename is the
  Windows-specific form.
- **`idea.properties`** — PhpStorm runtime properties, tuned for large
  monorepos (bigger intellisense/content-load limits, dynamic classpath for
  long Windows command lines, version-independent cache/log paths,
  UI tweaks).

## Install Locations

Drop the files into the per-version config directory for your platform. Both
files override IDE defaults on next start.

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\JetBrains\PhpStorm<version>\`                          |
| macOS   | `~/Library/Application Support/JetBrains/PhpStorm<version>/`      |
| Linux   | `~/.config/JetBrains/PhpStorm<version>/`                          |

Replace `<version>` with the installed release, e.g. `PhpStorm2026.3`.

You can also open these from inside PhpStorm via
**Help → Edit Custom VM Options…** and **Help → Edit Custom Properties…** —
the IDE will create the files in the right place for you.

## Platform-Specific vmoptions Filename

The vmoptions filename varies by OS. If you want the same JVM tuning
cross-platform, rename/duplicate as needed:

| OS      | Filename                   |
| ------- | -------------------------- |
| Windows | `phpstorm64.exe.vmoptions` |
| macOS   | `phpstorm.vmoptions`       |
| Linux   | `phpstorm64.vmoptions`     |

## Notes

- `idea.properties` sets `idea.system.path` and `idea.log.path` to
  `${user.home}/.PhpStorm/system` and `${user.home}/.PhpStorm/log`: per product
  rather than the default per-version
  `%LOCALAPPDATA%\JetBrains\PhpStorm<version>`. I don't run versions side
  by side, so this keeps one Defender exclusion and Local History
  across upgrades. The IDE never auto-cleans these folders. If
  something acts odd after an upgrade, use **File → Invalidate
  Caches…** and leave the Local History checkbox unticked.
- Heap is sized 4 GB min / 8 GB max (aggressive baseline for a
  multi-million-LOC monorepo on my 64 GB Windows 11 machine).
  Raise `-Xmx` only if the Memory Indicator shows post-GC usage
  sustained above 80%. Larger heaps hurt more than they help — full-GC
  pauses scale with heap and every extra GB is a GB stolen from the
  Windows file cache.
