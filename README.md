# Tachikoma-KL7 V1096

A KL7 profile for [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma) that selects LK Fastboot when **Volume Down and Power are both detected** during boot-mode selection.

The patch replaces the factory-key branch in an already Fenrir-patched MediaTek AArch64 LK image. It reuses the existing `boot_mode = 99` Fastboot path and updates the LK payload digest in Fenrir's certificate wrapper.

**Status:** tested on a TECNO Spark 30 Pro (KL7). The device owner confirmed successful flashing and all three boot modes below on December 6, 2026. The explicit KL7 patch also reproduces the reference output byte-for-byte.

**Reference firmware:** `v1096`, as identified by the device owner. The documented output is `tachikoma-KL7-v1096.bin`.

[Pattern and replacement](#kl7-pattern-and-replacement) · [Binary Changes](#binary-changes-kl7) · [Usage](#usage) · [Flash and Verify](#step-3-flash-and-verify-on-device)

## Tested boot modes

| Buttons used to boot | Confirmed result |
| --- | --- |
| Power + Volume Down | Fastboot |
| Power + Volume Up | Recovery |
| Power | Normal boot |

These results are from the device owner's physical tests. See the [device test report](docs/VERIFICATION.md#device-test-report) for the evidence scope. Keep a verified original LK backup before writing a bootloader partition.

## Requirements and scope

- Python 3.10 or newer; the patcher uses only the standard library.
- A compatible, already Fenrir-patched LK container. This program does not install Fenrir.
- The exact KL7 instruction pattern described in [Binary changes](docs/CHANGES.md#binary-changes).
- DTBO/keypad mapping consistent with Volume Up at index `0` and Volume Down at index `1`; LK index `2` reads the PMIC Power key.

The reference identifies itself as `kl7_h8916` and MT6789. This is evidence for that image, not a compatibility claim for every KL7 firmware version. The KJ7 profile inherited from upstream remains in the script but was not retested here.

## KL7 pattern and replacement

Below is the `kl7` entry in `DEVICES`, with byte pairs separated by spaces for readability. Each byte sequence is 32 bytes and decodes to the exact bytes used by `patch_lk_fastboot.py`.

```python
"kl7": {
    "name": "TECNO Spark 30 Pro (KL7)",
    "pattern": "20 00 80 52 90 3f 00 94 60 00 00 36 74 63 01 94 20 07 00 36 c0 00 80 52 8b 3f 00 94 63 e3 ff 97",
    "replacement": "20 00 80 52 90 3f 00 94 a0 00 00 36 40 00 80 52 8d 3f 00 94 20 ff ff 35 1f 20 03 d5 63 e3 ff 97",
    "auto": False,
},
```

## Behavior before and after

These rows describe the key branch after higher-priority modes have been considered. Earlier checks, including recovery and RTC-requested modes, can return before this branch.

| Input at the key check | Before this KL7 patch | After this KL7 patch |
| --- | --- | --- |
| Volume Up | Earlier recovery path selects mode `2` | Same recovery instructions |
| Volume Down + Power | Reads `proinfo[0x332]`: byte `1` selects Factory mode `4`; otherwise continues | Selects Fastboot mode `99` |
| Volume Down without Power | Same factory-flag check | Continues to the original downstream selector |
| Power without Volume Down | Reads key `6`, then continues | Continues without the old key-`6` read |
| No Volume Down | Reads key `6`, then continues to the downstream selector | Same downstream selector, without the old key-`6` read |

The current value of the device's `proinfo` flag was not read. The downstream selector still determines the mode when the Fastboot key combination is not detected.

## Before patching

```mermaid
flowchart TB
    O_START["Cold boot reaches LK initialization"] --> O_PRI{"Earlier mode checks<br/>select a mode?"}
    O_PRI -->|Yes| O_DISPATCH
    O_PRI -->|No| O_DOWN{"Volume Down detected?"}
    O_DOWN -->|No| O_KEY6["Read key 6; result unused here"]
    O_DOWN -->|Yes| O_FLAG{"proinfo enable_factory byte = 1?"}
    O_FLAG -->|Yes| O_FACTORY["Store boot_mode = 4 / Factory"]
    O_FLAG -->|No| O_KEY6
    O_KEY6 --> O_FALL["Original downstream selector"]
    O_FACTORY --> O_DISPATCH
    O_FALL --> O_DISPATCH{"Selected boot_mode = 99?"}
    O_DISPATCH -->|Yes| O_FB["Existing LK Fastboot path"]
    O_DISPATCH -->|No| O_LINUX["Linux / recovery / factory path"]
```

## After patching

```mermaid
flowchart TB
    N_START["Cold boot reaches LK initialization"] --> N_PRI{"Earlier mode checks<br/>select a mode?"}
    N_PRI -->|Yes| N_DISPATCH
    N_PRI -->|No| N_DOWN{"Volume Down detected?"}
    N_DOWN -->|No| N_FALL["Original downstream selector"]
    N_DOWN -->|Yes| N_POWER{"Power detected by detect_key(2)?"}
    N_POWER -->|No| N_FALL
    N_POWER -->|Yes| N_STORE["Existing stub at LK 0xA6B0<br/>Store boot_mode = 99"]
    N_STORE --> N_DISPATCH
    N_FALL --> N_DISPATCH{"Selected boot_mode = 99?"}
    N_DISPATCH -->|Yes| N_FB["Existing LK Fastboot path"]
    N_DISPATCH -->|No| N_LINUX["Linux / recovery / factory path"]
```

See [Boot flow](docs/BOOT_FLOW.md) for earlier mode priorities, the vendor RTC gate, the key branches, and final dispatch. Diagram sources are in [docs/diagrams](docs/diagrams/INDEX.md).

LK selects its Fastboot path before the Linux boot path. That explains the recovery purpose of this patch; it does not establish that Fastboot will work with every damaged image or on an untested device. A working boot chain, compatible LK, keypad configuration, and USB implementation are still required.

## Binary Changes (KL7)

On the 2,430,528-byte reference container, the patch changes **48 bytes**: **16 instruction bytes** and **32 cert2 digest bytes**. Five instruction words change within a 20-byte span. The surrounding Fenrir patches, all subimage headers, and other payloads remain identical to the input.

| File offset | LK offset | Before, file-byte order | After, file-byte order | Effect |
| --- | --- | --- | --- | --- |
| `0xA8C0` | `0xA6C0` | `60 00 00 36` | `A0 00 00 36` | No Volume Down now continues at `0xA6D4` |
| `0xA8C4` | `0xA6C4` | `74 63 01 94` | `40 00 80 52` | Factory-function call becomes `mov w0, #2` |
| `0xA8C8` | `0xA6C8` | `20 07 00 36` | `8D 3F 00 94` | Factory branch becomes `bl detect_key` for Power |
| `0xA8CC` | `0xA6CC` | `C0 00 80 52` | `20 FF FF 35` | Old key-6 argument becomes `cbnz w0, 0xA6B0`, reaching the Fastboot stub |
| `0xA8D0` | `0xA6D0` | `8B 3F 00 94` | `1F 20 03 D5` | Old key-6 call becomes `nop` |
| `0xC930A` | cert2 payload digest | Original LK SHA-256 | Updated LK SHA-256 | Updates the 32-byte digest over file range `[0x200, 0xC8800)` |

The matched 32-byte pattern begins at file offset `0xA8B8`; its first changed byte is at `0xA8C0`. All offsets above apply to the reference firmware. Full assembly and digest values are in [Binary changes](docs/CHANGES.md#binary-changes) and [Fenrir digest update](docs/CHANGES.md#fenrir-digest-update).

## Usage

### Step 1: Prepare a Fenrir-patched LK image

Use a compatible KL7 image with [Fenrir](https://github.com/RapliVx/fenrir) already applied. This patcher does not install Fenrir. Keep verified backups of `lk_a` and `lk_b` before changing either partition.

For a rooted device with ADB access, the following commands read the installed partitions into backup files. Choose unused backup filenames to preserve any earlier originals:

```sh
adb shell getprop ro.boot.slot_suffix
adb shell "su -c 'dd if=/dev/block/by-name/lk_a of=/sdcard/lk_a-backup.img bs=1048576'"
adb shell "su -c 'dd if=/dev/block/by-name/lk_b of=/sdcard/lk_b-backup.img bs=1048576'"
adb pull /sdcard/lk_a-backup.img
adb pull /sdcard/lk_b-backup.img
wc -c lk_a-backup.img lk_b-backup.img
sha256sum lk_a-backup.img lk_b-backup.img
```

Keep those files and their hashes. A backup records the installed contents; it does not establish that the image is compatible or already has Fenrir. An image already containing this KL7 Tachikoma patch will be rejected when used as patcher input.

### Step 2: Patch the image

Always pass **`kl7` explicitly**:

```sh
python3 patch_lk_fastboot.py kl7 input-fenrir.bin -o tachikoma-KL7-v1096.bin
```

Replace `input-fenrir.bin` with an existing compatible image. The `-o` argument selects the documented output name. Choose a different output path from the input and any existing backup; the script can overwrite an existing output file. Without `-o`, the output name follows the input, for example `input-fenrir-fastboot.bin`.

> Omitting the device argument still selects `kj7`. On the reference image, that default falls back to the generic scanner and produces a Volume-Down-only patch, not this KL7 Power-plus-Volume-Down variant.

The KL7 profile has `"auto": False`: an unmatched pattern returns an error without automatic fallback.

The reference run reports these offsets and whole-file SHA-256; the saved path follows the chosen `-o` argument:

```text
[KL7] Patched exact pattern @ file 0x00a8b8
Updated Fenrir cert2 SHA256 @ 0x0c930a
Saved: tachikoma-KL7-v1096.bin (2430528 bytes, sha256=3ecb14d6f6e98582eee9b6a6eebac7c7e5509fd2e997856282d2db87e3cd4528)
```

For a compatible full partition backup that has Fenrir but has not yet received Tachikoma, keep the partition image as the input:

```sh
python3 patch_lk_fastboot.py kl7 lk_a-backup.img -o lk_a-fastboot.img
sha256sum lk_a-fastboot.img
```

The patcher preserves the input size and bytes outside the code replacement and digest. A full partition image includes additional data, so its whole-file hash differs from the shorter reference container.

### Step 3: Flash and Verify on Device

The reference `.bin` is **2,430,528 bytes**; the captured `lk_a` partition image is **4,194,304 bytes** and contains additional data. Renaming or padding the short container does not reproduce that partition image. For the full-image workflow above, use `lk_a-fastboot.img` produced from the matching compatible partition backup.

Confirm the intended slot and use your established KL7 flashing method. If LK Fastboot is available and permits writing the partition, this is the host command form for a confirmed slot `a` target:

```sh
fastboot getvar current-slot
fastboot flash lk_a lk_a-fastboot.img
fastboot reboot
```

The image and target partition must correspond to the backup you patched. Keep the other slot's backup separately. The `fastboot flash` command is an installation example; firmware transfer over Fastboot was not captured or verified in this project. The owner confirmed successful flashing through their own procedure.

After Android boots, read back the partition you wrote and compare it with the full image. For the slot `a` example:

```sh
adb shell "su -c 'dd if=/dev/block/by-name/lk_a of=/sdcard/lk_a-readback.img bs=1048576'"
adb pull /sdcard/lk_a-readback.img
wc -c lk_a-fastboot.img lk_a-readback.img
sha256sum lk_a-fastboot.img lk_a-readback.img
```

Require matching file sizes and SHA-256 values. A readback comparison checks what was written; test the boot paths as well:

1. From a powered-off state, hold **Power + Volume Down** and confirm LK Fastboot opens.
2. Connect a computer and run the commands below to check USB detection, product, slot, and reboot.
3. Power off again, then hold **Power + Volume Up** and confirm recovery opens.
4. Boot with **Power alone** and confirm Android starts normally.
5. Check power-off charging without buttons, with Volume Down alone, and with Power/unplug. The charging animation on the reported ROM still stops at a lightning logo; this issue remains unresolved.

```sh
fastboot devices
fastboot getvar product
fastboot getvar current-slot
fastboot reboot
```

The owner reported the three boot paths, USB detection, and the listed Fastboot queries/reboot successful. Charging and button checks were reported successful as a group, except for the animation. See the [device test report](docs/VERIFICATION.md#device-test-report) for the distinction between those reports, partition readback, and offline checks.

## What changed

| Layer | Change |
| --- | --- |
| Python profile | Adds a KL7 exact pattern with automatic fallback disabled |
| Python patch selection | Respects the per-profile `auto` setting and reports an unmatched profile |
| Python logging | Reports the exact-pattern start instead of adding a fixed 20-byte offset |
| Python certificate lookup | Restricts the matching OID start to the first `0x80` cert2 bytes; also removes upstream's outer-tag check |
| LK code | Reuses five instruction slots to check Power after Volume Down and jump to the existing Fastboot stub |
| LK cert2 | Replaces the 32-byte SHA-256 digest of the modified LK payload |

See [Changes](docs/CHANGES.md) for the assembly, raw bytes, hash range, and source explanations. [UPSTREAM.patch](docs/UPSTREAM.patch) is the exact unified diff from the pinned upstream source to this folder's existing script.

## Verification and limits

The explicit KL7 CLI reproduced `tachikoma-KL7-v1096.bin` byte-for-byte. Tests also checked wrong policy signatures, a corrupt digest, a missing KL7 code pattern, and an already-patched image. Details and hashes are in [Verification](docs/VERIFICATION.md).

One existing validator limitation was confirmed: changing only the cert2 outer tag to `0x30`, while leaving the matching early hash block and Fenrir policy bytes intact, is accepted by this script. The early-hash rule is not equivalent to upstream's outer-wrapper check and is not a full certificate validator. This synthetic probe is not evidence that a genuine OEM-stock image is accepted. See [Certificate validation](docs/CHANGES.md#certificate-validation-change).

The device owner confirmed Fastboot, recovery, normal boot, USB detection, and the listed Fastboot host commands. Other firmware revisions remain unverified. The [verification record](docs/VERIFICATION.md) distinguishes owner reports, partition readback, and offline checks.

For power-off charging, the owner reported the instructed charging and button checks successful as a group, but the charging animation still stops at a lightning logo. The cause has not been isolated; see [Power-off charging](docs/VERIFICATION.md#power-off-charging).

## Publishing files

The `.gitignore` excludes firmware images and Python caches. Publish the script, documentation, diagrams, source diff, verification summary, attribution, and license text. Review any separate firmware distribution rights before uploading images; the patcher's license does not establish rights to vendor firmware.

Mermaid diagrams are embedded in Markdown for GitHub. They use basic flowchart syntax. Local static validation is recorded in the verification document; a GitHub/browser render has not been tested.

## Attribution and license

Based on [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma), pinned at commit [`2a5c02f409951863e6462cd8d567622e6eb65c5f`](https://github.com/RapliVx/Tachikoma/tree/2a5c02f409951863e6462cd8d567622e6eb65c5f), and its [Fenrir prerequisite](https://github.com/RapliVx/fenrir).

Container parsing, the generic AArch64 scanner, and digest handling derive from that source. The local KL7 pattern, replacement bytes, and other source differences are documented in [Changes](docs/CHANGES.md) and `docs/UPSTREAM.patch`.

The upstream `LICENSE` text is the **GNU Affero General Public License, version 3**. It is retained verbatim in [LICENSE](LICENSE). See [NOTICE.md](NOTICE.md) for provenance and the scope of this documentation.
