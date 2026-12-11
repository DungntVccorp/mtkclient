# Lotus S3 → Nura/pmOS headless (mainline 7.0.x) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Boot a console-only Nura/postmarketOS on the VNPT Lotus S3 LTE (MT6753) with the mt6735-mainline 7.0.x kernel, first as a RAM-only initramfs test from `recovery`, then installed to eMMC with SSH over USB.

**Architecture:** pmbootstrap runs in a privileged Kiri (docker-compatible) amd64 container with in-container qemu-aarch64 binfmt. A new device package `device-vnpt-lotuss3` plus a new DTS (patched into a local copy of `linux-postmarketos-mediatek-mt6735`) produce an Android v0 boot.img (gzip kernel + appended DTB + pmOS initramfs) that stock LK boots. Flashing is done from the Mac with `fastboot`. Rescue is done with mtkclient.

**Tech Stack:** pmbootstrap / pmaports (edge), Kiri (`kiri` = docker CLI), Alpine amd64 container, qemu-aarch64, Linux mt6735-mainline `mt6735-stable-7.0.y`, Python 3.9 (Mac) for checks, `fastboot`/`adb` at `~/sdk/android/platform-tools/`, mtkclient (`./mtk_venv/bin/python mtk.py … --vid 0x0e8d --pid 0x2000`).

**Spec:** `docs/superpowers/specs/2026-12-08-lotus-s3-nura-mainline-design.md`

## Global Constraints

- Device codename `vnpt-lotuss3`, DTB name `mediatek/mt6753-vnpt-lotuss3`, `ui=none`, pmaports channel `edge`.
- Boot image: Android header v0, pagesize 2048, base 0x40000000, kernel offset 0x00080000, ramdisk offset 0x04000000, tags offset 0x0e000000. The whole image must be **< 16 MiB** (boot and recovery are 0x1000000 each).
- The kernel must be from the `mt6735-stable-7.0.y` line (`uname -r` starts with `7.0.`).
- Measured facts (adb, 2026-12-08):
  - RAM banks: 0x40000000 + 0x60000000, 0xa0000000 + 0x1ffc0000, 0xc0000000 + 0x40000000 (about 3 GB).
  - LK framebuffer at 0xff370000, size 0xc90000.
  - Panel 720×1280, stride 2944 bytes (736 px × 4), 32 bpp, `nt35521_6735_dsi_vdo`.
- Only cpu0 is enabled in the DTS for this plan.
- Never write to: preloader/boot1/boot2, lk, nvram, nvdata, proinfo, protect1, protect2, seccfg, tee1/2, para. Writes are allowed **only** to `recovery`, `boot` and `userdata`.
- The Mac has no `telnet`. Use `nc 172.16.42.1 23` for the pmOS debug shell.
- macOS speaks CDC‑NCM natively but not RNDIS, so USB networking must stay on pmOS's default NCM gadget.
- Hard stop after ~3 work sessions without passing Task 5: report to the user and propose the 3.18 downstream fallback. Do **not** switch on your own.
- Task 6 starts only after the user explicitly approves the Task 5 results.
- Work tree: `~/nura-work` (scripts, pmbootstrap work dir, pmaports checkout). Nothing from it is committed to the mtkclient repo.

## Review Focus

1. **The boot image silently exceeds 16 MiB** (mainline Image.gz + initramfs). Fastboot may still flash a truncated image. `check_bootimg.py` must fail on size ≥ 0x1000000 (Task 3 test `test_rejects_oversize`).
2. **The DTB is not appended, or the wrong DTB is appended** (e.g. the Doogee one). LK then boots a kernel with no matching board and nothing is visible. `check_bootimg.py` must find `vnpt,lotuss3` after the gzip stream (Task 3 test `test_requires_lotus_dtb`).
3. **The binfmt registration is gone in a new container**, so pmbootstrap fails inside the aarch64 chroot with "Exec format error". `nura.sh` must register on every start and check it (Task 2, verification step 3).
4. **The phone drops out of USB networking after unplug/replug.** This is a spec pass criterion and easy to skip (Task 5, step 6).
5. **The `system` dump is incomplete or corrupt** (USB error mid-dump, as seen in `logs/log.txt` before). Rollback would then be impossible. Verify the dump size equals the partition size and record its sha256 (Task 1, step 2).

---

### Task 1: Rollback safety — dump `system`/`cache`, charge, unlock

**Files:**
- Modify: `~/Desktop/LotusS3_backup_20261204/SHA256SUMS` (append)
- Create: `~/Desktop/LotusS3_backup_20261204/system.bin`, `cache.bin`

- [ ] **Step 1: Dump.** With Android running and adb connected, start
  `./mtk_venv/bin/python mtk.py --vid 0x0e8d --pid 0x2000 r system,cache ~/Desktop/LotusS3_backup_20261204/system.bin,~/Desktop/LotusS3_backup_20261204/cache.bin`
  then run `adb reboot` to hit the preloader window.
  Expected: "All partitions were dumped" (or equivalent) with no USBError.
- [ ] **Step 2: Verify sizes and record checksums.**
  - `stat -f %z system.bin cache.bin` must equal 2625634304 (0x9c800000) and 419430400 (0x19000000). If the GPT (`printgpt`) disagrees with getvar, trust GPT and note it in the backup.log.
  - Then `shasum -a 256 system.bin cache.bin >> SHA256SUMS`.
- [ ] **Step 3: Get the real `userdata` size.** Run `mtk.py … printgpt` and record the userdata start/size in `backup.log`. Task 6 needs it.
- [ ] **Step 4: Charge.** Ask the user to charge to ≥ 80% in Android. Check with `adb shell dumpsys battery | grep level` (expect ≥ 80).
- [ ] **Step 5: Unlock** (wipes userdata; the user confirmed nothing needs keeping).
  1. In Android, enable Developer options → "OEM unlocking" (ask the user to tap).
  2. Run `adb reboot bootloader`.
  3. Run `fastboot flashing unlock`. If that is unknown, run `fastboot oem unlock`.
  4. The user confirms with Vol+ on the phone.
  - Verify with `fastboot getvar unlocked 2>&1 | grep unlocked`. Expected: `unlocked: yes`.
- [ ] **Step 6: Check that LK lets us boot a RAM image directly.** Run `fastboot boot ~/Desktop/LotusS3_backup_20261204/recovery.bin`.
  - If stock recovery appears, Task 5 can use `fastboot boot` and never needs to write to recovery. Record which way works in `~/nura-work/NOTES.md`.
  - If not, Task 5 flashes to `recovery`.
- [ ] **Step 7: Reboot to Android** (`fastboot reboot`). Expect it to come up after a factory reset.

### Task 2: Build environment in Kiri

**Files:**
- Create: `~/nura-work/Containerfile`: `FROM alpine:latest` (amd64). Packages: `python3 py3-pip git openssl sudo qemu-aarch64 e2fsprogs`, plus pmbootstrap from git (`https://gitlab.postmarketos.org/postmarketOS/pmbootstrap.git`, latest tag). Non-root user `builder` with passwordless sudo.
- Create: `~/nura-work/nura.sh`: the entry point that wraps everything.

**Interfaces:**
- Produces: `~/nura-work/nura.sh <cmd…>` runs `<cmd…>` inside the container. It always:
  - mounts `~/nura-work` at `/work`
  - runs as `--privileged`
  - mounts binfmt_misc and registers `qemu-aarch64` with the `F` flag (the magic/mask string verified on 2026-12-08)
  - sets `pmbootstrap` work dir to `/work/pmb`, with aports at `/work/pmb/cache_git/pmaports`
- Produces: `~/nura-work/nura.sh pmbootstrap …`, which later tasks use.

- [ ] **Step 1:** Build the image: `kiri build --platform linux/amd64 -t nura-builder ~/nura-work`. Expect it to succeed.
- [ ] **Step 2:** Run `~/nura-work/nura.sh pmbootstrap --version`. Expect a version string.
- [ ] **Step 3:** Run `~/nura-work/nura.sh sh -c 'cat /proc/sys/fs/binfmt_misc/qemu-aarch64 | head -1'`. Expect `enabled`. Run it twice in fresh containers to prove the registration is redone each start (Review Focus 3).
- [ ] **Step 4:** Run `~/nura-work/nura.sh pmbootstrap init` with:
  - channel edge, vendor `vnpt`, device `lotuss3` (new device → pmbootstrap offers to create the device package; accept with arch aarch64)
  - `ui=none`, default user `user`, hostname `lotuss3`

  Expected: `pmaports` cloned under `/work/pmb/cache_git/pmaports`, and `device/testing/device-vnpt-lotuss3/` created.
- [ ] **Step 5:** Run `cd ~/nura-work/pmb/cache_git/pmaports && git checkout -b vnpt-lotuss3 && git add -A && git commit -m "device-vnpt-lotuss3: scaffold"`.

### Task 3: Boot image checker (Mac-side, TDD)

**Files:**
- Create: `~/nura-work/scripts/check_bootimg.py`
- Test: `~/nura-work/scripts/test_check_bootimg.py` (unittest, Python 3.9, no deps)

**Interfaces:**
- Produces: `check(path: str, expect_compatible: bytes = b"vnpt,lotuss3") -> list[str]`, which returns a list of problems (empty = OK). Also a CLI `python3 check_bootimg.py <img>` that exits 0/1 and prints the problems.
- Checks:
  - magic `ANDROID!`
  - kernel_addr 0x40080000, ramdisk_addr 0x44000000, tags_addr 0x4e000000, pagesize 2048
  - total file size < 0x1000000
  - the kernel section starts with gzip magic `1f8b`
  - after the end of the gzip stream (use `zlib.decompressobj(31)` and its `unused_data`) there is an FDT (`d00dfeed`) whose bytes contain `expect_compatible`

- [ ] **Step 1: Write the failing tests.**
  - `test_stock_boot_passes_with_stock_compat`: `check(STOCK, b"mediatek,MT6753") == []`, with STOCK = `~/Desktop/LotusS3_backup_20261204/boot.bin`.
  - `test_requires_lotus_dtb`: `check(STOCK)` contains a message with `"vnpt,lotuss3"`.
  - `test_rejects_oversize`: a copy of STOCK padded to 0x1000000 bytes gives a message containing `"16 MiB"`.
  - `test_rejects_bad_offsets`: STOCK with the kernel_addr field (bytes 12–15) changed to 0x10008000 gives a message containing `"kernel_addr"`.
- [ ] **Step 2:** Run `python3 -m unittest ~/nura-work/scripts/test_check_bootimg.py -v`. Expect it to FAIL (module missing).
- [ ] **Step 3:** Implement `check()` as specified above.
- [ ] **Step 4:** Re-run. Expect 4 tests to pass. If `test_stock_boot_passes_with_stock_compat` fails on the compatible string, first read the stock DTB's root `compatible` with `strings stock_kernel.dtb | head`, fix the expected value in the test, and note that in NOTES.md.
- [ ] **Step 5:** Run `cd ~/nura-work && git init -q 2>/dev/null; git add scripts && git commit -m "check_bootimg: boot.img sanity checker"`.

### Task 4: Kernel 7.0.x + Lotus S3 DTS + deviceinfo

**Files:**
- Modify: `pmaports/device/*/linux-postmarketos-mediatek-mt6735/APKBUILD`. Find the real path with `git grep -l "pkgname=linux-postmarketos-mediatek-mt6735"`.
  - If it is not already a 7.0.x version, point `pkgver`/source at the newest `mt6735-stable-7.0.y` commit or tag of `gitlab.com/mt6735-mainline/linux` and update the checksums with `pmbootstrap checksum`.
  - Add `0001-arm64-dts-mediatek-add-vnpt-lotuss3.patch` to `source=`.
- Create: `…/linux-postmarketos-mediatek-mt6735/0001-arm64-dts-mediatek-add-vnpt-lotuss3.patch`. It adds `arch/arm64/boot/dts/mediatek/mt6753-vnpt-lotuss3.dts` and a `dtb-$(CONFIG_ARCH_MEDIATEK)` line to the Makefile.
- Modify: `pmaports/device/testing/device-vnpt-lotuss3/deviceinfo` and `APKBUILD` (depends on `linux-postmarketos-mediatek-mt6735`, `postmarketos-base`, `mkbootimg`).

**DTS content** (base: `mt6735p-doogee-x5pro.dts` from `mt6735-stable-7.0.y`):
- include `mt6735.dtsi` + `mt6328.dtsi`
- `model = "VNPT Lotus S3 LTE"`, `compatible = "vnpt,lotuss3", "mediatek,mt6753", "mediatek,mt6735"`
- `/chosen`:
  - `stdout-path = "framebuffer"`
  - `zimage64,cmdline-override = "console=tty0 ignore_loglevel clk_ignore_unused pd_ignore_unused regulator_ignore_unused PMOS_NO_OUTPUT_REDIRECT pmos.debug-shell"`
  - `simple-framebuffer` at `0xff370000` size `0xc90000`, 720×1280, stride `2944`, `a8r8g8b8`
- `memory@40000000`: three ranges from Global Constraints
- `reserved-memory`:
  - ramoops at `0x43f10000` size `0xe0000` (same record/console/ftrace/pmsg sizes as Doogee)
  - `no-map` for the framebuffer region
- delete cpu1–cpu3
- `&mmc0` exactly like Doogee (8‑bit, hs200/hs400 1.8 V, MT6328 vemc33/vio18). Do **not** enable mmc1 or the SD slot.
- `&pwrap`, `&usb2` (micro‑B connector), `&usb2phy`: okay
- same `&spm` VEN power-domain delete as Doogee
- No gpio-keys and no haptics (unknown GPIOs; out of scope)

**deviceinfo:**
- the boot values from Global Constraints
- `deviceinfo_arch="aarch64"`, `deviceinfo_chassis="handset"`
- `deviceinfo_dtb="mediatek/mt6753-vnpt-lotuss3"`, `deviceinfo_append_dtb="true"`, `deviceinfo_generate_bootimg="true"`
- `deviceinfo_flash_method="fastboot"`, `deviceinfo_flash_fastboot_partition_rootfs="userdata"`
- `deviceinfo_kernel_cmdline` = the same string as the cmdline-override (LK may honour either)
- leave `deviceinfo_usb_network_function` at its default (NCM)

- [ ] **Step 1: Kernel config check.** Run `~/nura-work/nura.sh pmbootstrap kconfig check linux-postmarketos-mediatek-mt6735`. Expect no missing options. In particular `USB_CONFIGFS_NCM`, `USB_MUSB_MEDIATEK`, `PHY_MTK_TPHY`, `MMC_MTK`, `FB_SIMPLE` or `DRM_SIMPLEDRM`, and `PSTORE_RAM` must be `y`/`m`. Add any that are missing to the package config.
- [ ] **Step 2: Build.** Run `~/nura-work/nura.sh pmbootstrap build --force linux-postmarketos-mediatek-mt6735 device-vnpt-lotuss3`. Expect success. Then `dtc -I dtb -O dts` on the built `mt6753-vnpt-lotuss3.dtb` must show `vnpt,lotuss3` and `0xff370000`.
- [ ] **Step 3: Produce the RAM-test image.**
  1. Run `~/nura-work/nura.sh pmbootstrap install --no-image`. Only the rootfs chroot gets built.
  2. Run `~/nura-work/nura.sh pmbootstrap export /work/out`.
  - Expected: `~/nura-work/out/boot.img` exists.
- [ ] **Step 4: Verify the image.** Run `python3 ~/nura-work/scripts/check_bootimg.py ~/nura-work/out/boot.img`. Expect exit 0. If it is oversize, check `deviceinfo_initfs_compression` and `--no-recommends`, and drop the optional initfs hooks.
- [ ] **Step 5:** Commit in pmaports: `git add -A && git commit -m "device-vnpt-lotuss3: mainline 7.0.y, DTS, deviceinfo"`.

### Task 5: RAM-only boot test → **user gate**

**Files:**
- Create: `~/nura-work/NOTES.md` (append the results of each attempt: date, image sha256, what was seen)

- [ ] **Step 1:** Run `adb reboot bootloader`. Then either:
  - `fastboot boot ~/nura-work/out/boot.img` (if Task 1 step 6 proved it works), or
  - `fastboot flash recovery ~/nura-work/out/boot.img` then `fastboot reboot recovery`. If LK does not support that, run `fastboot reboot`, then from Android run `adb reboot recovery`.
- [ ] **Step 2:** Expect the kernel log on screen (simplefb). Within about 30 s, `ifconfig` / `networksetup -listallhardwareports` on the Mac shows a new USB network interface with a 172.16.42.x address.
- [ ] **Step 3:** Run `printf 'uname -r; grep MemTotal /proc/meminfo; cat /proc/partitions | grep mmcblk0 | wc -l; ls /sys/class/power_supply\n' | nc -w 5 172.16.42.1 23`.
  - `uname -r` starts with `7.0.`
  - MemTotal ≥ 2,800,000 kB
  - the mmcblk0 count is ≥ the GPT partition count + 1 (the disk itself)
  - record what power_supply lists
- [ ] **Step 4:** Compare the partition names in `/sys/block/mmcblk0/mmcblk0p*/uevent` (PARTNAME) with `printgpt`. They must match.
- [ ] **Step 5:** Save the full `dmesg` to `~/nura-work/out/dmesg-ram-<n>.txt` with `printf 'dmesg\n' | nc 172.16.42.1 23 > …`.
- [ ] **Step 6:** Unplug USB for 10 s, plug it back, and repeat Step 3. Expect the same results (Review Focus 4).
- [ ] **Step 7: If no screen output and no network,** debug in this order:
  1. Confirm with `check_bootimg.py` that the DTB is appended.
  2. Boot stock recovery to prove the boot path is still fine.
  3. Try `pstore`: reboot straight into preloader (`adb reboot` is unavailable then, so hold Vol− while plugging USB), dump DRAM `0x43f10000`+`0xe0000` with the mtkclient DA (`peek`-style read). If it hangs, stop and don't retry that.
  4. Adjust the DTS and rebuild (Task 4 steps 2–4).

  Log each attempt in NOTES.md. Stop at about 3 sessions (Global Constraints).
- [ ] **Step 8: Gate.** Report Steps 3–6 to the user (dmesg excerpt and the pass/fail list) and **wait for approval** before Task 6. Boot back into Android with `fastboot reboot` or a power-key hold.

### Task 6: Install to eMMC (after user approval only)

- [ ] **Step 1:** Run `~/nura-work/nura.sh pmbootstrap config` and make sure the extra packages include `openssh-server`. Then run `~/nura-work/nura.sh pmbootstrap install --password <ask user> --split=false`. Expect a rootfs image under `/work/pmb/chroot_native/home/pmos/rootfs/vnpt-lotuss3.img`. It must be smaller than the userdata size from Task 1 step 3.
- [ ] **Step 2:** Flash:
  - `adb reboot bootloader`
  - `fastboot flash userdata <sparse rootfs>` (get the sparse image via `pmbootstrap export` or `img2simg` in the container; fastboot splits it by the 128 MiB max-download-size)
  - `fastboot flash boot ~/nura-work/out/boot.img`. For this step, rebuild boot.img **without** `pmos.debug-shell` in the cmdline and rerun `check_bootimg.py`.
  - `fastboot flash recovery ~/Desktop/LotusS3_backup_20261204/recovery.bin`
- [ ] **Step 3:** Run `fastboot reboot`. Within about 60 s, `ssh user@172.16.42.1 'uname -r; df -h /; cat /etc/os-release | head -2'`:
  - `uname -r` gives 7.0.x
  - `/` is on mmcblk0pN = userdata
  - the os-release shows postmarketOS/Nura
- [ ] **Step 4:** On the phone over SSH, run `touch ~/persist-test && sudo reboot`. After it comes back, `ssh … ls ~/persist-test` must exist.
- [ ] **Step 5:** Write the rollback recipe into NOTES.md: mtkclient `w boot,recovery,system,cache` from the backup, then a factory reset. Commit `~/nura-work` with `git add -A && git commit -m "lotuss3: installed, notes"`.
- [ ] **Step 6:** Report to the user.
