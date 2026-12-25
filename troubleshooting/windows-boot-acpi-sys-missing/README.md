# Windows stuck on Automatic Repair: missing `ACPI.sys` (0xc000000f)

A laptop looping on **Automatic Repair**, with 38 logged repair attempts and no cause found. The real problem was one missing driver, `ACPI.sys`. I restored it from the copy Windows keeps in its own component store, without reinstalling.

| | |
|---|---|
| **Machine** | HP ProBook 6540b, legacy BIOS boot |
| **System** | Windows 10 version 1903 (image 10.0.18362.1256), 64-bit |
| **Symptom** | Automatic Repair loop, Safe Mode fails too |
| **Error** | `\Windows\System32\drivers\ACPI.sys`, code `0xc000000f` |
| **Cause** | `ACPI.sys` missing from `System32\drivers` |
| **Fix** | Copy the full 804,880-byte file back from `WinSxS` |

> ⚠️ **Before you copy any command:** drive letters change between environments. In this case Windows was `D:` in the recovery environment and `E:` from the USB stick. Always check with `diskpart` first, and back up your data before running repairs.

## Quick fix

If your screen names a missing driver, boot from a Windows USB stick, press **Shift + F10**, and replace `E:` with your own Windows drive:

```bat
dir /s /a E:\acpi.sys
cd /d E:\Windows\WinSxS\amd64_dual_acpi.inf*18362.1_none*
dir acpi.sys
copy acpi.sys E:\Windows\System32\drivers\
dir E:\Windows\System32\drivers\acpi.sys
wpeutil reboot
```

`18362.1` is the build found on this machine. Yours will probably differ, so use the folder that the first command shows.

---

# Part 1: Diagnosis

![Automatic Repair screen](images/01-automatic-repair.jpg)

## 1. Find the Windows partition

From **Advanced options > Command Prompt**:

```bat
dir C:
```

![dir C: returns File not found](images/02-dir-c-empty.jpg)

`C:` looks empty, but nothing is lost. In the recovery environment, letters are assigned differently, so I listed the volumes:

```bat
diskpart
list volume
exit
```

![Volumes seen from the recovery environment](images/03-diskpart-volumes.jpg)

| Letter | Size | Role |
|---|---|---|
| `C:` | 100 MB | Boot partition (hidden files) |
| `D:` | 97 GB | **Windows** |
| `F:` | 200 GB | Second partition |
| `E:` | 539 MB | Recovery (hidden) |

## 2. First suspect: an unfinished update

```bat
dir D:\
```

![dir D: shows the $Windows.~BT folder](images/04-dir-d-windows-bt.jpg)

Two folders stand out:

- **`$Windows.~BT`** (28/08/2026): working folder of a Windows upgrade. The last successful boot was on 27/08/2026.
- **`found.000`** (26/08/2026): created when `chkdsk` recovers damaged file fragments, so the file system had already had a problem.

The dates make an interrupted update the main suspect. They don't prove that it removed the driver.

## 3. Check the file system

```bat
chkdsk D: /f
```

![chkdsk finds no problem](images/05-chkdsk-clean.jpg)

No file system errors and 0 KB in bad sectors. Note that `/f` does not read the whole disk surface, so this is not a full hardware test.

## 4. Check the system files

```bat
sfc /scannow /offbootdir=D:\ /offwindir=D:\Windows
```

![sfc finds corrupted files it cannot repair](images/06-sfc-corrupted.jpg)

`sfc` found corrupted files and could not repair some of them. It doesn't name them on screen, but it shows that the problem is in Windows itself.

## 5. Cancel the pending updates

```bat
dism /image:D:\ /cleanup-image /revertpendingactions
```

![dism cancels the pending actions](images/07-dism-revert-pending.jpg)

The command succeeded, and the rollback runs at the next restart. **Result:** still stuck on Automatic Repair, and Safe Mode didn't work either.

## 6. Back up, then rebuild the boot files

```bat
bcdedit /export D:\BCD_backup
bcdboot D:\Windows /s C: /f BIOS
```

![BCD backup and bcdboot](images/08-bcd-backup-bcdboot.jpg)

`/export` doesn't work together with `/store`: my first attempt combined them and failed, as the screenshot shows.

> Side effect: after `bcdboot`, the recovery menu was no longer offered on this machine. Have a bootable USB stick ready before this step.

## 7. Read the repair log

```bat
notepad D:\Windows\System32\LogFiles\Srt\SrtTrail.txt
```

![SrtTrail.txt shows 38 repair attempts](images/09-srttrail-38-attempts.jpg)

38 repair attempts, every test marked as successful, and the final verdict: the tool could not determine the cause.

## 8. The real error appears

After the restart, a different screen finally named the file:

![Recovery screen naming ACPI.sys](images/10-real-error-acpi.jpg)

`ACPI.sys` is the driver Windows uses for power management and hardware enumeration. It is loaded at boot in every mode, which explains why Safe Mode failed too.

---

# Part 2: Repair

## 9. Boot from a USB stick

I used a **Ventoy** stick with a Windows 10 ISO: **Esc > F9** on this HP, choose the ISO, then **Boot in normal mode**. On the language screen, **Shift + F10** opens a command prompt.

![Ventoy menu](images/11-ventoy.jpg)

## 10. Check the letters again

![Volumes seen from the USB stick](images/12-volumes-from-usb.jpg)

Windows had moved from `D:` to **`E:`**, and `D:` was now the USB stick.

## 11. Confirm that the file is missing

```bat
dir E:\Windows\System32\drivers\acpi.sys
```

![ACPI.sys not found in the drivers folder](images/13-acpi-missing.jpg)

## 12. Find a healthy copy

```bat
dir /s /a E:\acpi.sys
```

![Three copies found in WinSxS](images/14-three-copies.jpg)

| Folder in `WinSxS` | Size | Usable? |
|---|---|---|
| `...18362.1110_none_...\f` | 35,943 bytes | ❌ Update delta |
| `...18362.1110_none_...\r` | 35,664 bytes | ❌ Update delta |
| `...18362.1_none_...` | **804,880 bytes** | ✅ Complete file |

The `\f` and `\r` folders hold forward and reverse **deltas**, not full files. Copying one of them would not have worked.

I also didn't take the driver from the USB stick: its ISO was Windows 10 20H2, a different build from the installed 1903.

## 13. Copy it back and verify

```bat
cd /d E:\Windows\WinSxS\amd64_dual_acpi.inf*18362.1_none*
copy acpi.sys E:\Windows\System32\drivers\
dir E:\Windows\System32\drivers\acpi.sys
```

![File copied and verified](images/15-copy-and-verify.jpg)

The size matches: 804,880 bytes. Then I restarted with `wpeutil reboot`.

## 14. Result

![Loading screen after the reboot](images/16-after-reboot.jpg)

The `ACPI.sys` error no longer appeared, and the laptop moved on to the loading screen.

---

# Lessons learned

1. **Find the real error first.** 38 automatic repairs said "unknown cause". One screen gave the file name.
2. **Never assume `C:` is Windows** in a recovery environment.
3. **Look at the file size, not just the name.** Two of the three `acpi.sys` files were unusable.
4. **`WinSxS` can save a reinstall** when only one or two files are missing.
5. **Back up before changing anything**, including the BCD.

# Recommended follow-up

- Back up the user data first.
- Run `dism /online /cleanup-image /restorehealth`, then `sfc /scannow`, because `sfc` had reported other corrupted files.
- Run a full disk test from the BIOS (`Esc > F2` on this HP).
- Plan a supported system: version 1903 no longer receives security updates.
