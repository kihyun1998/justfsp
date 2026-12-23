# thegraph

## What this project is

An open-source file system proxy (FSP) for Windows, its kernel driver and user-mode library both written in Rust, licensed MIT OR Apache-2.0.

## References

| Source | Informs | Reached by | Binding |
|---|---|---|---|
| WinFsp (GPLv3: read, never copy or translate code) | how it works | its source tree and `doc/`, github.com/winfsp/winfsp — raw | example |
| Microsoft file system driver docs | how it works | learn.microsoft.com/windows-hardware/drivers/ifs — **summarized** | binding |
| Microsoft `fastfat` and `cdfs` samples (MS-PL: read, never copy code) | how it works | `filesys/` in github.com/microsoft/Windows-driver-samples — raw | example |
| windows-drivers-rs | how it works | its source tree, github.com/microsoft/windows-drivers-rs — raw | example |
| Dokany (driver and library LGPL: docs and the MIT `tests/fstest/` only) | how it works | github.com/dokan-dev/dokany — raw | example |
| fuser | how it works | its source tree, github.com/cberner/fuser — raw | example |
