# Mounting without a driver of our own

Status: open. Researched 2026-12-23, nothing decided and nothing prototyped. `docs/agents/thegraph.md` still describes the original goal, a Windows kernel driver in Rust.

## Why the original goal is in doubt

- By default, 64-bit Windows does not load a kernel driver without a trusted signature. A test-signed driver loads only with test signing turned on, which can require turning Secure Boot off ([TESTSIGNING](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option)).
- Submitting a driver to Microsoft for signing needs a Hardware Dev Center account with at least one EV certificate ([code signing requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs)). No free route was found.
- Whether an individual can get that certificate and account is unsettled: certificate vendors contradict each other, and Microsoft's registration page asks for company information without ruling individuals out.
- The maintainer sees no reason to build a driver that cannot be signed for ordinary users.

## Candidate direction

One Rust API, with a backend per OS that uses what the OS already ships.

| OS | Backend | Ground |
|---|---|---|
| Windows 11 24H2 or later | SMB server on loopback | The SMB client connects to other TCP ports from 24H2; Microsoft lists admin permissions as a prerequisite ([SMB ports](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-ports)) |
| macOS | NFS server on loopback | `mount_nfs` takes `port=`; [FUSE-T](https://github.com/macos-fuse-t/fuse-t) works this way |
| Linux | FUSE | In the kernel; [fuser](https://github.com/cberner/fuser) mounts through `fusermount3` |

Set aside so far:

- ProjFS: meant for high-speed backing stores, and projects into a directory.
- Cloud Files API: meant for sync engines, and works on NTFS volumes only.
- WebDAV: the Windows WebClient service is deprecated.
- FSKit on macOS: projects using it report that its entitlement cannot be signed by a free developer account and that the user has to enable the extension.

## Existing work to build on or overlap with

- [paltaio/rust-smb-server](https://github.com/paltaio/rust-smb-server) (MIT): embeddable SMB 2/3 server with replaceable backends. Its completeness was not checked.
- [cberner/fuser](https://github.com/cberner/fuser) (MIT): Linux FUSE, and an experimental macOS NFS backend behind `experimental-macos-nfs`.
- WinFsp is GPLv3. Its exception covers linking to its DLL and shipping its unmodified installer, not its source.

## Not verified

- Windows connecting to an SMB server on the same machine through another port.
- Whether that works without admin permissions, and which sign-in and SMB signing the client demands.
- Speed against a driver, and whether file contents ever reach the local disk through client caching.

## Next

1. Decide between the driver-free direction and the original goal.
2. If driver-free, prototype the Windows connection first, since the plan falls without it. It needs a Windows 11 24H2 machine.
3. Update `docs/agents/thegraph.md` to the decision, then resume the design questions: purpose, test machines, API shape.
