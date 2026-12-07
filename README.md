# Tachikoma-KL7 V1077

An adaptation of [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma) for the **TECNO Spark 30 Pro (KL7)**. Hold **Power + Volume Down** during boot to enter LK Fastboot.

## Choose a version

[v1096](https://github.com/Dadobye/Tachikoma-KL7/tree/v1096) · [v1077](https://github.com/Dadobye/Tachikoma-KL7/tree/v1077)

Each version branch contains its own patcher, prebuilt image, and test record. The LK patterns differ; choose the version that matches your input image. The `main` branch uses v1096.

**Current profile: v1077.**

The v1077 profile replaces the factory-key branch in a Fenrir-patched LK image. It checks both keys, selects Fastboot mode `99`, and updates the LK digest in Fenrir's certificate wrapper.

## Tested on KL7

The owner reported successful flashing and these boot tests with `tachikoma-kl7-v1077.bin`:

| Buttons | Result |
| --- | --- |
| Power + Volume Down | Fastboot |
| Power + Volume Up | Recovery |
| Power | Normal boot |

USB detection and the listed Fastboot commands also worked, according to the owner. Offline charging remains unconfirmed. See the [test record](docs/VERIFICATION.md#device-test-report).

[Download](#prebuilt-image) · [Pattern](#kl7-pattern-and-replacement) · [Binary changes](#binary-changes-kl7) · [Usage](#usage) · [Flash and verify](#step-3-flash-and-verify-on-device) · [Known issues](#known-issues)

## Prebuilt image

Use [tachikoma-kl7-v1077.bin](prebuilt/tachikoma-kl7-v1077.bin) and its [SHA-256 checksum](prebuilt/tachikoma-kl7-v1077.bin.sha256). Save both files in the same directory and verify the copy:

```sh
sha256sum -c tachikoma-kl7-v1077.bin.sha256
```

The patched container is **2,439,504 bytes**. To patch a full partition backup and produce `lk_a-fastboot.img`, follow [Flash and verify](#step-3-flash-and-verify-on-device).

## Before you start

- Use Python 3.10 or newer. No extra packages are needed.
- Start with a compatible LK container that already has [Fenrir](https://github.com/RapliVx/fenrir). This script does not install it.
- Keep verified backups of both LK partitions before flashing.

The reference image contains `kl7_h8916` and MT6789 identifiers. The profile uses index `0` for Volume Up, `1` for Volume Down, and `2` for PMIC Power. Other firmware revisions are untested. The inherited KJ7 profile is available; select `kl7` for this patch.

## KL7 pattern and replacement

The `kl7` entry from `patch_lk_fastboot.py`, shown with spaces between bytes. Each sequence is 32 bytes:

```python
"kl7": {
    "name": "TECNO Spark 30 Pro (KL7)",
    "pattern": "20 00 80 52 fc 3f 00 94 60 00 00 36 11 65 01 94 20 07 00 36 c0 00 80 52 f7 3f 00 94 63 e3 ff 97",
    "replacement": "20 00 80 52 fc 3f 00 94 a0 00 00 36 40 00 80 52 f9 3f 00 94 20 ff ff 35 1f 20 03 d5 63 e3 ff 97",
    "auto": False,
},
```

The v1077 and v1096 patterns differ. This profile calls `detect_key` at `LK+0x1A6AC`; v1096 uses `0x1A4FC`. See the [version comparison](docs/CHANGES.md#differences-from-v1096).

## Binary Changes (KL7)

The output differs from the recorded input in **47 bytes**: 16 code bytes across five instructions and 31 bytes in the 32-byte cert2 digest field. That input already had a mismatched LK digest. The [input provenance](docs/VERIFICATION.md#input-provenance) explains how a private staging copy was used to reproduce the output.

| File offset | LK offset | Before, file-byte order | After, file-byte order | Effect |
| --- | --- | --- | --- | --- |
| `0xA8C0` | `0xA6C0` | `60 00 00 36` | `A0 00 00 36` | No Volume Down now continues at `0xA6D4` |
| `0xA8C4` | `0xA6C4` | `11 65 01 94` | `40 00 80 52` | Factory-function call becomes `mov w0, #2` |
| `0xA8C8` | `0xA6C8` | `20 07 00 36` | `F9 3F 00 94` | Factory branch becomes `bl detect_key` for Power |
| `0xA8CC` | `0xA6CC` | `C0 00 80 52` | `20 FF FF 35` | Old key-6 argument becomes `cbnz w0, 0xA6B0`, reaching the Fastboot stub |
| `0xA8D0` | `0xA6D0` | `F7 3F 00 94` | `1F 20 03 D5` | Old key-6 call becomes `nop` |
| `0xCA40A` | cert2 payload digest | Historical stored LK digest | Updated LK SHA-256 | Writes the 32-byte digest over file range `[0x200, 0xC9900)` |

The pattern starts at file `0xA8B8`; the first changed byte is at `0xA8C0`. These offsets apply to the reference firmware. See [Changes](docs/CHANGES.md#binary-changes) for the assembly and [digest values](docs/CHANGES.md#fenrir-digest-update).

## Usage

### Step 1: Prepare a Fenrir-patched LK image

Start with an LK image that has Fenrir but has not received this Tachikoma patch. On a rooted device with ADB access, these commands back up the installed LK partitions. Choose unused filenames:

```sh
adb shell getprop ro.boot.slot_suffix
adb shell "su -c 'dd if=/dev/block/by-name/lk_a of=/sdcard/lk_a-backup.img bs=1048576'"
adb shell "su -c 'dd if=/dev/block/by-name/lk_b of=/sdcard/lk_b-backup.img bs=1048576'"
adb pull /sdcard/lk_a-backup.img
adb pull /sdcard/lk_b-backup.img
wc -c lk_a-backup.img lk_b-backup.img
sha256sum lk_a-backup.img lk_b-backup.img
```

Keep the backups and hashes. They contain whatever is currently installed, so check their compatibility and Fenrir status before using them as input. The script rejects an image that already has this KL7 Tachikoma patch.

The recorded `kl7-fenrir.bin` has a mismatched LK digest and is rejected. Use an input with valid Fenrir hashes; the script does not repair input digests.

### Step 2: Patch the image

Always pass **`kl7` explicitly**:

```sh
python3 patch_lk_fastboot.py kl7 input-fenrir.bin -o tachikoma-kl7-v1077.bin
```

Replace `input-fenrir.bin` with your input path. Use a new output filename: the script can overwrite an existing file. Without `-o`, it names the output after the input, such as `input-fenrir-fastboot.bin`.

> Keep `kl7` in the command. Without it, the script selects `kj7`; on this reference image, its scanner produces a Volume-Down-only patch.

KL7 uses `"auto": False` and stops with an error if its exact pattern is missing.

Reference output from the digest-valid staging copy:

```text
[KL7] Patched exact pattern @ file 0x00a8b8
Updated Fenrir cert2 SHA256 @ 0x0ca40a
Saved: tachikoma-kl7-v1077.bin (2439504 bytes, sha256=8fc1cde24168c6e2be65057d41a793a02bdcb1e3874d4d9d9e74c44b9d3252de)
```

To patch a compatible full partition backup with Fenrir and no Tachikoma, use that backup directly:

```sh
python3 patch_lk_fastboot.py kl7 lk_a-backup.img -o lk_a-fastboot.img
sha256sum lk_a-fastboot.img
```

The patcher keeps the input size and all bytes outside the code replacement and digest.

### Step 3: Flash and Verify on Device

Check the full backup's size: it may contain data beyond the **2,439,504-byte** reference container. Renaming or padding the short file does not recreate a full partition image. Use `lk_a-fastboot.img` made from the matching full backup.

Confirm the target slot and use your established KL7 flashing method. If LK Fastboot permits partition writes and the target is slot `a`, the command is:

```sh
fastboot getvar current-slot
fastboot flash lk_a lk_a-fastboot.img
fastboot reboot
```

Match the image and target partition to the backup you patched. This `fastboot flash` example has not been tested for firmware transfer in this project. The owner flashed successfully through their own procedure.

After Android boots, read back the written partition. For slot `a`:

```sh
adb shell "su -c 'dd if=/dev/block/by-name/lk_a of=/sdcard/lk_a-readback.img bs=1048576'"
adb pull /sdcard/lk_a-readback.img
wc -c lk_a-fastboot.img lk_a-readback.img
sha256sum lk_a-fastboot.img lk_a-readback.img
```

The sizes and SHA-256 values must match. Then check the boot paths:

1. From a powered-off state, hold **Power + Volume Down** and confirm LK Fastboot opens.
2. Connect a computer and run the Fastboot commands below.
3. Power off again, then hold **Power + Volume Up** and confirm recovery opens.
4. Boot with **Power alone** and confirm Android starts normally.
5. Check power-off charging without buttons, with Volume Down alone, and with Power/unplug. Compare the battery level too. Offline charging remains unconfirmed.

```sh
fastboot devices
fastboot getvar product
fastboot getvar current-slot
fastboot reboot
```

## Boot flow

Recovery and RTC checks run before the patched key branch. If the key combination is absent there, LK continues to the original downstream selector. The patch replaces the factory-flag check and skips the old key-`6` read.

<details>
<summary>Before and after diagrams</summary>

### Before patching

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

### After patching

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

</details>

The [boot-flow notes](docs/BOOT_FLOW.md) cover the mode priorities and dispatch. Fastboot runs before Linux, but still needs a working boot chain, compatible LK, keypad mapping, and USB support.

## Known issues

- Offline charging and its animation remain unconfirmed. See the [charging notes](docs/VERIFICATION.md#power-off-charging).
- The script does not check the outer cert2 tag. A synthetic `0x30` tag passes when the early hash block and Fenrir policy bytes still match. This differs from upstream's wrapper check; it is not a test of genuine OEM-stock acceptance. See the [validator details](docs/CHANGES.md#certificate-validation-change).

## Further reading

- [Source changes](docs/CHANGES.md) and the exact [upstream diff](docs/UPSTREAM.patch).
- [Test results and hashes](docs/VERIFICATION.md), including reproduction of `tachikoma-kl7-v1077.bin`.
- [Mermaid sources](docs/diagrams/INDEX.md). The diagrams passed static checks; browser/GitHub rendering is untested.

## Credits and license

Based on RapliVx's [Tachikoma at `2a5c02f`](https://github.com/RapliVx/Tachikoma/tree/2a5c02f409951863e6462cd8d567622e6eb65c5f). Container parsing, the generic scanner, and digest handling come from that source; Fenrir is also by [RapliVx](https://github.com/RapliVx/fenrir).

The original [GNU AGPLv3 license](LICENSE) is included unchanged. [NOTICE.md](NOTICE.md) records the source and reference-image provenance. The reference binary is included under `prebuilt/`; the patcher's license does not grant rights to vendor firmware.
