# Tachikoma-KL7 V1096

A KL7 profile for [RapliVx/Tachikoma](https://github.com/RapliVx/Tachikoma) that selects LK Fastboot when **Volume Down and Power are both detected** during boot-mode selection.

The patch replaces the factory-key branch in an already Fenrir-patched MediaTek AArch64 LK image. It reuses the existing `boot_mode = 99` Fastboot path and updates the LK payload digest in Fenrir's certificate wrapper.

**Status:** tested on a TECNO Spark 30 Pro (KL7). The device owner confirmed successful flashing and all three boot modes below on December 6, 2026. The explicit KL7 patch also reproduces the reference output byte-for-byte.

**Reference firmware:** `v1096`, as identified by the device owner. The documented output is `tachikoma-KL7-v1096.bin`.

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

## Usage

Always pass **`kl7` explicitly**:

```sh
python3 patch_lk_fastboot.py kl7 input-fenrir.bin -o tachikoma-KL7-v1096.bin
```

Replace `input-fenrir.bin` with an existing compatible image. The `-o` argument explicitly selects the documented output name, `tachikoma-KL7-v1096.bin`. Choose a different output path from the input and any existing backup. The script can overwrite an existing output file.

> Omitting the device argument still selects `kj7`. On the reference image, that default falls back to the generic scanner and produces a Volume-Down-only patch, not this KL7 Power-plus-Volume-Down variant.

The KL7 profile has `"auto": False`: if its exact pattern does not match, it returns an error without falling back to a guessed location.

The verified reference run printed:

```text
[KL7] Patched exact pattern @ file 0x00a8b8
Updated Fenrir cert2 SHA256 @ 0x0c930a
```

`0xA8B8` is the beginning of the 32-byte matched pattern, not the first changed byte. The first changed byte is at file offset `0xA8C0`.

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

## What changed

| Layer | Change |
| --- | --- |
| Python profile | Adds a KL7 exact pattern with automatic fallback disabled |
| Python patch selection | Respects the per-profile `auto` setting and reports an unmatched profile |
| Python logging | Reports the exact-pattern start instead of adding a fixed 20-byte offset |
| Python certificate lookup | Restricts the matching OID start to the first `0x80` cert2 bytes; also removes upstream's outer-tag check |
| LK code | Reuses five instruction slots to check Power after Volume Down and jump to the existing Fastboot stub |
| LK cert2 | Replaces the 32-byte SHA-256 digest of the modified LK payload |

On the reference, the 32-byte profile replacement contains **16 bytes that differ**; another **32 digest bytes differ**, giving **48 changed bytes** in a 2,430,528-byte file. The actual changed instruction span is 20 bytes. These counts describe different things and are not interchangeable.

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
