# Cross-Platform Portable Kali Linux Workstation

**IT infrastructure and Linux administration lab | Anthony Rucker | December 2026**

## Project overview

I designed, configured, troubleshot, and validated a portable Linux workstation using a single 2 TB external WD drive across a Lenovo Windows 11 laptop and a MacBook Air M1.

The drive contains two independent Kali Linux installations: native x86-64 Kali for the Lenovo and a separate ARM64 Kali virtual machine for Apple Silicon, stored externally and launched through UTM. A shared exFAT partition enables file exchange across Windows, macOS, and both Kali environments.

**Status:** Core lab completed and verified through hands-on boot, storage, and security checks. This repository documents a personal, authorized lab, not a universal boot image or a security testing tool.

## System architecture

| Environment | Architecture | Execution method |
| --- | --- | --- |
| Lenovo / Windows 11 | x86-64 | Internal Windows installation |
| Lenovo / Kali Linux | x86-64 (AMD64) | Native boot from external WD |
| MacBook Air M1 / macOS | ARM64 | Internal macOS installation |
| MacBook Air M1 / Kali Linux | ARM64 (aarch64) | UTM / QEMU VM stored on external WD |

The Apple Silicon Kali VM is virtualized; it does not boot natively on macOS. The two Kali installations are independent and have separate local user accounts.

## External drive partition layout

| Partition | Filesystem | Approximate size (decimal) | Purpose |
| --- | --- | ---: | --- |
| EFI system partition | FAT32 | 999.3 MB | Lenovo UEFI boot |
| Kali-Lenovo | ext4 | 500 GB | Native Kali Linux root filesystem |
| Linux swap | swap | 8 GB | Native Kali swap |
| Kali-Mac | APFS | 500 GB | External ARM64 UTM virtual machine |
| SHARED | exFAT | 991.4 GB | Cross-platform files |

The physical disk uses a GPT partition map. Displayed capacity varies by operating system and decimal/binary units.

## Project implementation

1. Prepared the external drive and used VMware Workstation Pro to install AMD64 Kali to the WD.
2. Identified and resolved a first-boot issue involving a read-only root filesystem and a failing graphical display manager. Verified writable root, EFI, active swap, and zero failed systemd units after recovery.
3. Booted Kali directly on the Lenovo and verified native execution; confirmed Windows 11 remained bootable.
4. Added an APFS volume for the UTM ARM64 Kali virtual machine on the MacBook, installed the guest, and verified it could boot from the externally stored VM package.
5. Created a separate exFAT shared volume in the remaining space and tested the same file from all four environments.
6. Configured UTM VirtFS sharing to access the shared volume inside the ARM64 guest. Diagnosed a permission-denied condition and completed an authorized elevated read/write test.
7. Restored Lenovo Secure Boot and verified it was enabled in Windows.
8. Verified correct shutdown, reconnection, and safe ejection after an improper-ejection warning.

## Verification commands and results

### Linux guest and native system checks

```sh
uname -m
systemd-detect-virt
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
findmnt -no SOURCE,OPTIONS /
systemctl --failed --no-pager
```

| Check | Observed result |
| --- | --- |
| Lenovo Kali native execution | `systemd-detect-virt` returned `none` |
| Mac Kali architecture | `aarch64` |
| Mac Kali virtualization | `qemu` |
| Root filesystem | Read-write on both Kali environments after troubleshooting |
| Failed system services | Zero reported during verification |

### Windows PowerShell

```powershell
Confirm-SecureBootUEFI
```

The post-restoration check returned `True` in an Administrator PowerShell session. A standard session returned an access-denied error because elevated privileges were required.

### macOS Terminal

```sh
uname -m
df -h /System/Volumes/Data
sw_vers
diskutil list external
```

The Mac host reported `arm64`. The system checks verified architecture, storage, operating system version, and external disk visibility.

### Cross-platform storage validation

The same file was created or updated in all four environments. The final contents, read back from macOS and the UTM guest, were:

```text
Cross-platform storage test successful
Windows 11 storage test successful
Native Kali Linux storage test successful
Mac Kali Linux storage test successful
```

This demonstrated persistent read/write access to the shared data across the four environments. The guest share was mounted manually with VirtFS/9P; permanent user-permission mapping and automated mounting were not configured.

## Troubleshooting and safeguards

| Issue | Resolution / lesson |
| --- | --- |
| Read-only Linux root and display-manager failure | Diagnosed mount state and service logs, restored normal filesystem operation, and retested |
| Windows Secure Boot query access denied | Ran the authorized security check in an elevated PowerShell session |
| Shared-folder permission denied in Mac Kali | Confirmed the share was mounted, used authorized elevation for the test file, and confirmed the host received the update |
| macOS improper-ejection notification | Reconnected the WD, verified the VM still booted, and used a full guest shutdown followed by safe ejection of all WD volumes |
| Different CPU architectures | Used an independent ARM64 VM rather than attempting to boot the Lenovo AMD64 installation on Apple Silicon |

The project does not require replacing macOS. Firmware, encryption, and disk changes are device-specific; verify disk identities and maintain backups before making changes. Never publish credentials, recovery keys, disk serial numbers, MAC addresses, UUIDs, or unrelated private information.

## Project documentation

- Windows / Lenovo lab guide: installer setup, native boot, firmware restoration, shared storage.
- Mac / Apple Silicon lab guide: external ARM VM, APFS/exFAT partitioning, VirtFS sharing, troubleshooting, and safe ejection.

The two project-specific PDFs can be added to this repository after review. The larger master technical guides are maintained separately as broader personal reference manuals.

## Screenshots and evidence

I documented the lab with photos of the verification screens. Publish only cropped and redacted copies. Suggested evidence filenames (add the actual images before uncommenting the corresponding Markdown):

- `01-lenovo-native-kali.png` — native desktop or virtualization check
- `02-external-partition-layout.png` — GPT/exFAT/APFS layout
- `03-windows-secure-boot-restored.png` — final `True` result
- `04-mac-utm-arm64.png` — ARM64/QEMU verification
- `05-utm-shared-storage.png` — VirtFS mount and successful read/write
- `06-cross-platform-storage-test.png` — all four successful test lines

<!-- Uncomment only after matching redacted image files are uploaded in the repository root.
![Native Kali on Lenovo](01-lenovo-native-kali.png)
![External partition layout](02-external-partition-layout.png)
![Windows Secure Boot restored](03-windows-secure-boot-restored.png)
![ARM64 Kali in UTM](04-mac-utm-arm64.png)
![UTM shared storage](05-utm-shared-storage.png)
![Cross-platform storage test](06-cross-platform-storage-test.png)
-->

## Technologies and demonstrated skills

Kali Linux, Windows 11, macOS, PowerShell, Linux shell, VMware Workstation Pro, UTM, QEMU, ARM64, AMD64, GPT, UEFI, Secure Boot, APFS, ext4, FAT32, exFAT, VirtIO, VirtFS/9P, systemd, troubleshooting, technical documentation, and cross-platform systems administration.

## References

- [Kali Linux documentation](https://www.kali.org/docs/)
- [UTM documentation](https://docs.getutm.app/)
- [Microsoft PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Apple Disk Utility user guide](https://support.apple.com/guide/disk-utility/welcome/mac)

## Author

Anthony Rucker — personal IT infrastructure and cybersecurity learning portfolio.
