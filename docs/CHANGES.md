# KL7 source and binary changes

This document describes `patch_lk_fastboot.py` and its reference output, `tachikoma-KL7-v1096.bin`, for firmware `v1096` as identified by the owner. It covers the explicit KL7 profile; the generic Volume-Down-only scanner remains inherited from upstream.

The upstream comparison is [RapliVx/Tachikoma at `2a5c02f409951863e6462cd8d567622e6eb65c5f`](https://github.com/RapliVx/Tachikoma/blob/2a5c02f409951863e6462cd8d567622e6eb65c5f/patch_lk_fastboot.py). [UPSTREAM.patch](UPSTREAM.patch) contains the complete source diff.

## Python changes

### Explicit KL7 profile

The local script adds this registry entry:

```python
"kl7": {
    "name": "TECNO Spark 30 Pro (KL7)",
    "pattern": "20008052903f0094600000367463019420070036c00080528b3f009463e3ff97",
    "replacement": "20008052903f0094a0000036400080528d3f009420ffff351f2003d563e3ff97",
    "auto": False,
},
```

Both byte strings are 32 bytes. They match a sequence at `LK+0xA6B8`, which corresponds to file offset `0xA8B8` in the reference container. The pattern is unique in that reference. The script itself uses `find()`, not a uniqueness assertion; this uniqueness was checked separately.

The KL7 hex strings use compact notation, while the upstream KJ7 strings separate each byte with a space. The patcher decodes both with `bytes.fromhex()`: `"20 00 80 52"` and `"20008052"` produce the same four bytes. Spaces between byte pairs affect readability only; the compact notation does not change matching or replacement behavior.

The entry retains the initial Volume Down check, replaces the following instruction slots, and retains the downstream call at `LK+0xA6D4`.

### Per-profile automatic fallback

Upstream tries its AArch64 scanner whenever the exact pattern is absent. The local version tries it only when:

```python
not patched and dev.get("auto", True)
```

KL7 sets `auto` to `False`. An unmatched KL7 pattern therefore aborts instead of silently using the generic layout. KJ7 still inherits `True`.

The default device argument remains `kj7`. Adding a KL7 profile does not change that default. Use `python3 patch_lk_fastboot.py kl7 ...` to select the documented Power-plus-Volume-Down implementation.

### Exact-match log offset and failure message

The exact-match log now reports `file_off`, the start of the matched pattern. Upstream reports `file_off + 20`, which was tailored to its original pattern layout. Neither logging change modifies firmware bytes.

After exact matching and any permitted fallback, the local version uses a common failure branch and includes the selected device key in its error. The updated control flow sets `patched = True` after a successful automatic scan.

### Certificate validation change

The local script adds:

```python
FENRIR_HASH_WINDOW_END = 0x80
```

It changes acceptance of the `FENRIR_OID + sha256(lk)` match from:

```python
if pos != -1:
```

to:

```python
if 0 <= pos < FENRIR_HASH_WINDOW_END:
```

This bounds the **start of the matching OID**, relative to cert2, to less than `0x80`. It does not require the entire digest block to fit below `0x80`.

The local script also removes upstream's explicit `c2[:1] in (b"\xa0", b"\x03")` check. These are two distinct changes. The early-hash constraint is not an equivalent implementation of the outer-tag check.

A synthetic probe confirmed the difference: changing only the reference cert2 outer tag to `0x30`, while preserving the early matching hash block and Fenrir policy signatures, still produces an output. Real OEM-stock input was not available for testing, and acceptance of this fixture must not be described as acceptance of a genuine stock image.

Both LK and optional `bl2_ext` policy-signature checks remain in the source. Header parsing, branch encoding, the generic scanner, SHA-256 calculation, and writing the final output are otherwise inherited. Source diff and tests report the validator as it exists; no correction was applied during documentation preparation.

### Explicit KL7 patcher workflow

This is the file-processing path for an explicit `kl7` invocation. The gate labels summarize the source checks; they do not add validation that the program lacks.

```mermaid
flowchart TB
    T_START["CLI explicitly selects kl7"] --> T_PARSE["Read image and parse subimages"]
    T_PARSE --> T_POLICY{"LK and optional bl2_ext<br/>Fenrir policy checks pass?"}
    T_POLICY -->|No| T_ABORT["Return error; do not write output"]
    T_POLICY -->|Yes| T_CERT{"LK cert2 subimage present?"}
    T_CERT -->|No| T_ABORT
    T_CERT -->|Yes| T_DIGEST{"Matching OID and LK digest<br/>start before cert2 offset 0x80?<br/>Outer tag is not checked"}
    T_DIGEST -->|No| T_ABORT
    T_DIGEST -->|Yes| T_MATCH{"Exact KL7 pattern found?"}
    T_MATCH -->|No, auto is disabled| T_ABORT
    T_MATCH -->|Yes| T_REPLACE["Replace the 32-byte KL7 pattern span"]
    T_REPLACE --> T_HASH["Hash modified LK using the validated range"]
    T_HASH --> T_UPDATE["Replace 32-byte LK cert2 digest"]
    T_UPDATE --> T_WRITE["Write output and print whole-file SHA-256"]
```

## Binary changes

These addresses apply to the reference image only. LK starts at file offset `0x200`; for LK code:

```text
file offset = LK-relative offset + 0x200
```

The exact profile replaces file bytes `[0xA8B8, 0xA8D8)`. The first two instructions and final instruction are retained. Five instruction words change within `[0xA8C0, 0xA8D4)`:

| File offset | LK offset | Before, file-byte order | After, file-byte order | Effect |
| --- | --- | --- | --- | --- |
| `0xA8C0` | `0xA6C0` | `60 00 00 36` | `A0 00 00 36` | No Volume Down now skips directly to `0xA6D4` |
| `0xA8C4` | `0xA6C4` | `74 63 01 94` | `40 00 80 52` | Factory-function call becomes `mov w0, #2` |
| `0xA8C8` | `0xA6C8` | `20 07 00 36` | `8D 3F 00 94` | Factory branch becomes `bl detect_key` |
| `0xA8CC` | `0xA6CC` | `C0 00 80 52` | `20 FF FF 35` | Old key-`6` argument becomes conditional Fastboot branch |
| `0xA8D0` | `0xA6D0` | `8B 3F 00 94` | `1F 20 03 D5` | Old key-`6` call becomes `nop` |

Instructions are AArch64 and little-endian. A changed instruction can retain some original bytes: five changed 4-byte words contain only 16 unequal bytes in this reference.

### Before

```asm
; LK-relative offsets
0xA6B0: mov  w8, #0x63
0xA6B4: b    0xA5FC
0xA6B8: mov  w0, #1
0xA6BC: bl   0x1A4FC             ; detect_key(1): Volume Down
0xA6C0: tbz  w0, #0, 0xA6CC
0xA6C4: bl   0x63494             ; check enable_factory
0xA6C8: tbz  w0, #0, 0xA7AC      ; return 0 -> Factory mode 4
0xA6CC: mov  w0, #6
0xA6D0: bl   0x1A4FC             ; key-6 result unused here
0xA6D4: bl   0x3460              ; downstream reason selector
```

The function at `0x63494` reads `proinfo[0x332]`, compares the byte with `1`, and returns `0` when equal, `1` otherwise. The old `tbz` selects Factory mode only when its return bit is zero. The actual device flag was not read.

### After

```asm
0xA6B0: mov  w8, #0x63
0xA6B4: b    0xA5FC
0xA6B8: mov  w0, #1
0xA6BC: bl   0x1A4FC             ; Volume Down
0xA6C0: tbz  w0, #0, 0xA6D4      ; not pressed -> downstream selector
0xA6C4: mov  w0, #2              ; Power key index
0xA6C8: bl   0x1A4FC             ; detect_key(2)
0xA6CC: cbnz w0, 0xA6B0          ; pressed -> existing Fastboot stub
0xA6D0: nop
0xA6D4: bl   0x3460
```

`detect_key(2)` takes the PMIC Power branch in the existing key reader. Both checks must observe their keys as pressed; they are sequential samples, not a simultaneous-event detector or a timed long-press implementation.

The new `cbnz` reaches `0xA6B0`, which loads `99` into `w8`. Its existing branch reaches `0xA5FC` and stores that byte at `LK+0xF31F0`. Later, `mt_boot_init()` compares the selected mode with `99` at `0xD0C0` and calls `0x572C` from `0xD0C8` for the Fastboot path.

No-Volume-Down and Volume-Down-without-Power now both reach the original downstream selector at `0xA6D4` without the old key-`6` call. The selector itself is unchanged.

## Fenrir digest update

| Property | Reference value |
| --- | --- |
| First LK cert2 wrapper | `A0 58`, Fenrir OVERRIDE |
| Digest file offset | `0xC930A` |
| Digest range | `[0xC930A, 0xC932A)` |
| Hashed file range | `[0x200, 0xC8800)` |
| Hashed content | LK payload and alignment padding |
| Length | 32 bytes |

Before:

```text
6fc1f54e76279c1b7786ae7a6f79735a6b560bd852e00ff73c607b9269f9b332
```

After:

```text
2496fb6961c387e84ba3e2dcc208297100d086115f04d12f7722c0619ec5ddca
```

The digest changes because the LK code changes. The stored header digest still matches, every subimage header is identical, and the original X.509 certificate suffix is unchanged. Updating a Fenrir hash override is not signing with an OEM private key.

Whole-file SHA-256 is different from the LK payload digest because the container also includes headers, certificates, `bl2_ext`, `aee`, and the LK DTB.

## Byte counts and unchanged areas

- Profile replacement span: 32 bytes.
- Changed instruction-word span: 20 bytes across five instructions.
- Unequal instruction bytes: 16.
- Unequal digest bytes: 32.
- Total unequal bytes: 48 of 2,430,528.

The byte comparison confines all differences to those code slots and the LK cert2 digest. The `bl2_ext`, `aee`, and `lk_main_dtb` payloads, all subimage headers, and other certificate content are identical to the reference input. This task does not modify `proinfo`, kernel code, the Android framework, or a live partition.

See [Boot flow](BOOT_FLOW.md) for all documented branches and [Verification](VERIFICATION.md) for evidence and limitations.
