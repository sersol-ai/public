# ThinkPad T480s: Thunderbolt firmware (NVM) from Linux

For a T480s (20L7/20L8) whose Thunderbolt NVM is old (for example 14.0) when
Lenovo's Windows updater will not work.

> **Warning.** A wrong image or an interrupted write can permanently disable
> Thunderbolt, and possibly charging on that port and docking. Firmware cannot be
> downgraded. **The write step below has not been run by the author yet.** Use at
> your own risk.

## Try `fwupd` first

```bash
fwupdmgr refresh
fwupdmgr get-devices
fwupdmgr get-updates
```

On the tested machine `fwupd` showed the Thunderbolt controller at 14.00 as
updatable, but offered no Thunderbolt update. If it offers one to you, use
`fwupdmgr update` and ignore the rest of this page.

## Get the image

Download Lenovo's T480s package
[`n22th11w.exe`](https://download.lenovo.com/pccbbs/mobiles/n22th11w.exe)
(NVM 23, [release notes](https://download.lenovo.com/pccbbs/mobiles/n22th11w.txt)).
Extract it without installing, in Windows:

```
n22th11w.exe /VERYSILENT /DIR=C:\Temp\tbfw /EXTRACT="YES"
```

It contains `TBT.bin` and `AssistTBT.bin`. Lenovo's updater appears to use
`AssistTBT.bin` when BIOS Assist Mode is on and `TBT.bin` when it is off. That is
inferred from text in the updater, not documented. **These steps assume BIOS
Assist Mode is off.**

SHA-256 of `TBT.bin` from that package:

```
34d48a544b3f31cf2778a9c752a44bbec6291d62a25c92d4ea5e61d884ff83fe
```

## Prepare

- Ubuntu live USB, "Try" mode.
- Battery well charged, charger on the **non-Thunderbolt** USB-C port.
- A Thunderbolt device (such as the dock) in the Thunderbolt port, so the
  controller stays powered. Do not touch it.
- Lid open. BIOS Assist Mode off.
- Copy `TBT.bin` to your home folder.

## 1. Check and back up (no writes)

```bash
sha256sum ~/TBT.bin

cd /sys/bus/thunderbolt/devices/0-0
cat vendor_name device_name vendor device nvm_version
ls -d nvm_active* nvm_non_active*

sudo cat nvm_active*/nvmem > ~/nvm-backup.bin
ls -l ~/nvm-backup.bin
```

Stop unless the hash matches, the vendor is Lenovo, there is exactly one
`nvm_active` and one `nvm_non_active` folder, and the backup is not empty.

Copy the backup off the machine. It will not undo a bad flash on its own, but
could help someone with a chip programmer.

## 2. Write and activate

```bash
D=/sys/bus/thunderbolt/devices/0-0
sudo dd if="$HOME/TBT.bin" of="$(ls -d $D/nvm_non_active*)/nvmem"
```

If `dd` reports any error, stop here. Nothing has been activated yet.

```bash
echo 1 | sudo tee $D/nvm_authenticate
```

The controller and dock may disappear for a while. Do not unplug, suspend or
power off. Wait a few minutes.

## 3. Verify

```bash
cat /sys/bus/thunderbolt/devices/0-0/nvm_authenticate   # 0x0 means success
cat /sys/bus/thunderbolt/devices/0-0/nvm_version        # expect 23.0
```

## Reference

Linux kernel documentation:
[Thunderbolt, upgrading NVM](https://docs.kernel.org/admin-guide/thunderbolt.html).
